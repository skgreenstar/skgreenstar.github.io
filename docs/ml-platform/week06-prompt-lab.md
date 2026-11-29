---
description: "고정 응답 생성 대역으로 인용 실패, 답변 보류, 승격·롤백을 재현."
editLink: false
---

# 실습 · 인용 검사와 롤백

[6주차 학습 정리](/ml-platform/study-week-06)

## 인용 검증과 프롬프트 롤백

아래 코드를 `week06_lab.py`로 저장해 `python week06_lab.py`를 실행한다. 표준 라이브러리만 사용하며 검색기는 단어 겹침을 계산한다. v1은 인용을 생략하고 v2는 인용을 붙이도록 생성 대역을 고정했다.

<details>
<summary>실습 코드 열기</summary>

~~~python
import json
import re

DOCS = {
    "RUN-01": "GPU 파드가 Pending이면 먼저 FailedScheduling 이벤트를 확인한다.",
    "RUN-02": "Ready 엔드포인트가 없으면 Service selector와 Readiness를 확인한다.",
    "RUN-03": "색인 교체는 검색 평가 통과 후 승인된 버전으로 진행한다.",
}
PROMPTS = {
    1: "질문에 짧게 답한다.",
    2: "제공된 문서만 사용하고 답변에 문서 ID를 붙인다.",
}
LABELS = {"production": 1, "staging": 2}


def retrieve(question):
    terms = set(re.findall(r"\w+", question.lower()))
    ranked = sorted(
        DOCS,
        key=lambda doc_id: len(terms & set(re.findall(r"\w+", DOCS[doc_id].lower()))),
        reverse=True,
    )
    return [doc_id for doc_id in ranked if terms & set(
        re.findall(r"\w+", DOCS[doc_id].lower())
    )][:2]


def fake_generate(question, prompt, evidence):
    """Deterministic stand-in for the vLLM call."""
    doc_id, excerpt = next(iter(evidence.items()))
    if prompt == PROMPTS[2]:
        return excerpt, [doc_id]
    return excerpt, []


def ask(question, label="production"):
    version = LABELS[label]
    retrieved = retrieve(question)
    evidence = {doc_id: DOCS[doc_id] for doc_id in retrieved}
    answer, citations = (
        fake_generate(question, PROMPTS[version], evidence)
        if evidence else ("문서에서 근거를 찾지 못했습니다.", [])
    )
    if evidence and (not citations or not set(citations) <= evidence.keys()):
        status = "citation_failed"
    else:
        status = "answered" if evidence else "no_evidence"
    return {
        "prompt_label": label,
        "prompt_version": version,
        "index_version": "runbooks-1",
        "retrieved_ids": retrieved,
        "citations": citations,
        "status": status,
        "answer": answer if status != "citation_failed" else "인용 검증 실패",
    }


question = "GPU Pending FailedScheduling"
before = ask(question)
candidate = ask(question, "staging")
missing = ask("출장비 한도", "staging")
assert before["status"] == "citation_failed"
assert candidate["status"] == "answered" and candidate["citations"] == ["RUN-01"]
assert missing["status"] == "no_evidence"

history = []
for reason, target in [("fixture-gate-passed", 2), ("rollback-drill", 1)]:
    history.append({"from": LABELS["production"], "to": target, "reason": reason})
    LABELS["production"] = target
    response = ask(question)
    assert response["prompt_version"] == target
    assert response["status"] == ("answered" if target == 2 else "citation_failed")
    print(json.dumps({"promotion": history[-1], "response": response}, ensure_ascii=False))
print(json.dumps({"before": before, "candidate": candidate, "missing": missing}, ensure_ascii=False))
~~~

</details>

| 로컬 실행에서 확인한 요청 | Label | 실제 버전 | 인용 | 상태 |
| --- | --- | --- | --- | --- |
| GPU Pending, 승격 전 | production | v1 | 없음 | citation_failed |
| GPU Pending, 후보 확인 | staging | v2 | RUN-01 | answered |
| 출장비, 근거 없음 | staging | v2 | 없음 | no_evidence |
| GPU Pending, 승격 후 | production | v2 | RUN-01 | answered |
| GPU Pending, 롤백 후 | production | v1 | 없음 | citation_failed |

롤백은 이전 버전의 동작까지 되돌린다. 이 실습에서는 의도적으로 인용을 누락하는 v1로 복귀시켜 그 사실을 드러냈다. 운영에서는 사전에 검증된 버전을 복귀 대상으로 둔다. 로컬 label 조회는 메모리 딕셔너리라 즉시 반영된다. 여러 Pod와 Langfuse SDK를 연결한 실험으로 확장할 때는 각 Pod에 요청을 보내고 **요청 시각·Pod·선택된 버전·응답 상태**를 기록하면 전파 지연을 별도로 측정할 수 있다.

다음에 이 구조를 실제 서비스에 적용한다면, 배포 비교에 사용할 질문과 기대 근거 ID부터 고정하겠다. 같은 질문이 달라졌을 때 이전 답변의 검색 결과와 프롬프트 버전을 꺼낼 수 있어야, 다음 변경에서도 무엇이 개선됐는지 설명할 수 있다.
