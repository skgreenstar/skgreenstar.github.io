---
description: "RAG 서비스를 운영하며 배운 검색·생성 진단과 프롬프트 변경 검증을 CH12~13 실습으로 정리한다."
editLink: false
---

# 6주차 · RAG 챗봇에서 프롬프트 운영까지

> **어제 맞았던 질문에 오늘 다른 답이 나왔다. 바뀐 건 문서일까, 검색 결과일까, 프롬프트일까?**

통신 서비스의 RAG 시스템에서 검색 품질과 응답 지연을 함께 봤다. Qdrant를 Kubernetes에서 운영하면서 검색이 안정적으로 응답하는지 확인했고, 생성된 답이 검색 문서에 충실한지도 따로 확인했다. 이후 전문가를 추천하는 에이전트에서는 Neo4j의 관계 조회와 Qdrant의 의미 검색을 함께 사용했다. 여기서는 어느 경로에서 후보가 나왔는지 알아야 추천 이유를 설명할 수 있었다.

두 경험을 바탕으로 6주차에서는 **답변 한 건을 보고 검색부터 생성까지 어디서 달라졌는지 찾는 방법**을 정리한다. [5주차 GitOps 실습](/ml-platform/week05-gitops)에서 모델 버전을 고정했듯, 이번에는 요청에 사용한 검색 인덱스와 프롬프트 버전까지 남긴다.

## CH12 · 답이 틀렸을 때 어느 단계부터 볼까

공개 실습에는 가상의 Kubernetes 운영 런북을 사용했다. 질문은 “GPU 파드가 Pending일 때 무엇부터 확인해?”로 잡았다. 런북에는 스케줄링 이벤트를 먼저 보라고 적혀 있다. 화면에 엉뚱한 답이 나왔을 때 나는 아래 순서로 확인하겠다.

| 관찰 | 먼저 확인할 위치 | 비교할 기록 |
| --- | --- | --- |
| 검색 결과에 GPU 런북이 없다 | 검색 | 질의, 인덱스 버전, 후보 ID와 순위 |
| 검색 결과에는 있는데 모델에 전달되지 않았다 | 컨텍스트 조립 | 검색 후보 ID와 실제 입력에 포함된 ID |
| GPU 런북을 전달했지만 다른 조치를 답했다 | 생성 | 프롬프트 버전, 모델 리비전, 생성 설정, 근거와 답변 |
| 조치는 맞았는데 출처가 빠졌다 | 응답 검증 | 허용 인용 ID, 반환된 인용 ID, 검증 상태 |

전문가 추천에서 관계 조회 결과와 의미 검색 결과를 따로 봤던 것처럼, 런북 챗봇에서도 검색 결과와 모델에 실제로 전달된 문서를 따로 남긴다. 검색 후보를 늘렸더라도 토큰 예산 때문에 정답 문서가 컨텍스트에서 밀렸다면, 검색 순위만 보고는 이유를 찾기 어렵다. 인용 검증도 두 단계로 본다. **실제로 전달한 문서 ID를 인용했는지**는 코드로 확인하고, **그 문서가 답변의 주장까지 뒷받침하는지**는 평가 문항과 근거를 대조한다.

### vLLM을 붙여도 요청 경로는 그대로 추적한다

챗봇 API가 질의 정리, 검색, 컨텍스트 조립과 인용 검증을 담당한다. 생성기는 OpenAI 호환 API 뒤에 두고, GPU 환경에서는 vLLM으로 연결하는 구성을 잡았다. 이번에 실행해 확인한 범위는 아래의 로컬 Python 실습까지다. EKS 구성에서 RAG API는 내부 Service를 통해 GPU Pod를 호출한다. 로컬 생성기를 교체할 때도 같은 질문과 색인을 사용하면 어느 단계에서 차이가 생겼는지 비교하기 쉽다. [vLLM 서빙 문서](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/) · [AWS EKS 추론 워크로드](https://docs.aws.amazon.com/eks/latest/userguide/ml-realtime-inference.html)

운영에서 응답이 느려지면 전체 p95와 함께 검색 시간, 생성 대기, 첫 토큰까지의 시간(TTFT), 토큰 생성 속도를 본다. 근거 검증이 끝날 때까지 응답을 버퍼링하는 구성이라면, **vLLM의 첫 토큰 시간과 사용자가 화면에서 답을 보기 시작하는 시간**을 따로 잰다.

## CH13 · 프롬프트 한 줄을 어떻게 배포할까

런북 예제에서는 v1의 짧은 답변 지시에 v2에서 **제공된 근거만 사용하고 문서 ID를 붙인다**는 규칙을 추가했다. 무엇 때문에 결과가 바뀌었는지 보려면 모델과 색인, 검색 조건을 고정하고 프롬프트만 바꿔야 한다. 근거가 있는 질문에서는 인용과 핵심 조치를, 근거가 없는 질문에서는 답변 보류를 확인한다.

| 남길 기록 | 예시 | 확인할 내용 |
| --- | --- | --- |
| 평가 대상 | `runbook-answer/v2`, `runbooks-1`, 평가 실행 ID | 어떤 조합을 검증했는가 |
| 승격 이력 | `production: v1 → v2`, 승인자·시각·사유 | 누가 어떤 근거로 바꿨는가 |
| 요청 trace | `trace_id`, `prompt_version=2`, `index_version=runbooks-1`, `pod` | 이 답변에는 어떤 버전이 쓰였는가 |

Langfuse를 연결한다면 요청에서 조회한 프롬프트 객체를 generation span에 연결하고, label과 함께 해석된 숫자 버전을 남기겠다. 여러 Pod가 각자 프롬프트를 캐시하면 `production`을 옮긴 시각과 각 Pod가 새 버전을 쓰기 시작한 시각이 다를 수 있다. 그래서 관리자 화면에서 label을 확인한 뒤, 복제본별 응답 trace에서도 목표 버전을 확인해야 승격을 완료할 수 있다. 이 차이는 [스터디의 복제본별 프롬프트 실험](https://sirzzang.github.io/MLOps-ML-Platform-Engineering-13-01-01-Prompt-Label-Response-Version/)에서 확인할 수 있다.

## 로컬 실습 · 인용 검증과 프롬프트 롤백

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
