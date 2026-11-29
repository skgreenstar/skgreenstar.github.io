---
description: "CH12~13 스터디. RAG 챗봇과 vLLM 서빙, Langfuse 프롬프트 승격·롤백을 연결한다."
---

# 6주차 · RAG 챗봇에서 프롬프트 운영까지

> **같은 질문인데 답이 바뀌었다면 무엇부터 확인해야 할까?** 검색한 문서, 실제로 쓴 프롬프트 버전, 모델과 생성 설정을 한 요청에 묶어야 이유를 좁힐 수 있다.

[5주차 GitOps와 모델 승격](/ml-platform/week05-gitops)에서는 배포할 모델 버전을 추적했다. CH12~13에서는 배포 대상을 **모델·프롬프트·검색 인덱스의 조합**으로 넓힌다. 실습 사례는 공개용으로 작성한 가상의 Kubernetes 운영 런북 챗봇이다.

::: info 검증 범위
Python 표준 라이브러리로 검색, 인용 계약, 프롬프트 승격·롤백을 로컬에서 재현했다. 생성은 고정 응답을 반환하는 테스트 대역을 사용했다. 실제 LLM 응답 품질과 EKS·vLLM·Langfuse 통합은 아래의 별도 실습 설계에 해당한다.
:::

## CH12 · 답변이 만들어지는 경로

| 경로 | 처리 흐름 | 남길 정보 |
| --- | --- | --- |
| 오프라인 색인 | 런북 수집 → 제목·절 단위 분할 → 임베딩 → 후보 색인 등록 | 문서 리비전, chunk ID, 임베딩 모델, 색인 버전 |
| 온라인 검색 | 질문 → 질의 임베딩 → 검색·필터 → 컨텍스트 구성 | 색인 버전, 검색 후보와 순위, 실제로 모델에 넣은 chunk ID |
| 온라인 생성 | 프롬프트 버전 확정 → vLLM 호출 → 인용 검증 → 응답 | 프롬프트 버전, 모델 리비전과 설정, 인용 ID, 상태·지연 |

책의 DakkaBot 실습은 FAISS 검색과 Chainlit UI, Langfuse 트레이스를 연결한다. 운영 런북 사례에서는 `FailedScheduling` 같은 정확한 용어 검색과 “Pod가 노드에 안 올라가요”처럼 풀어 쓴 질문을 모두 고려한다. 실제 구성에서는 키워드 검색과 벡터 검색을 각각 측정한 뒤 필요하면 합친다. 검색 단계에서 문서 권한과 문서 상태를 적용하고, 정답 근거가 부족하면 답변을 보류한다.

후속 질문인 “그럼 다음엔 뭘 확인해?”는 직전 턴을 참고해 검색용 질문으로 다시 쓴다. 프롬프트를 조립할 때는 모델 컨텍스트 한도에서 출력 토큰과 지시문 공간을 확보하고, 잘린 문서 ID는 인용 검증의 허용 목록에서도 제거한다. 근거 문서의 문장은 데이터로 취급하고 답변 지시와 분리한다.

### vLLM을 붙이는 위치

챗봇 API가 검색과 프롬프트 조립을 맡고, vLLM은 OpenAI 호환 `/v1/chat/completions`에서 텍스트를 생성한다. 아래 명령은 지원 GPU와 vLLM이 설치된 환경에서 생성 서버를 단독 점검하는 예시다. Apple Silicon에서는 동일한 API 경계를 유지하면서 로컬 생성기를 Ollama 등으로 교체해 파이프라인을 먼저 확인할 수 있다.

~~~bash
vllm serve Qwen/Qwen2.5-1.5B-Instruct --served-model-name runbook-llm
~~~

~~~bash
curl -fsS http://localhost:8000/v1/models
curl -fsS http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"runbook-llm","messages":[{"role":"user","content":"RUN-01: 먼저 FailedScheduling 이벤트를 확인한다. 이 문서를 근거로 GPU Pod Pending의 첫 점검 항목을 답해줘."}],"temperature":0,"max_tokens":100}'
~~~

EKS에서는 **챗봇 UI → RAG API → 내부 Service → vLLM GPU Pod** 흐름으로 배치한다. 색인은 RAG API가 조회하고 GPU Pod는 생성 요청만 처리한다. KServe를 사용하면 InferenceService와 런타임으로 같은 역할을 구성할 수 있다. 클러스터 적용 전 GPU 리소스 할당, 이미지와 모델 리비전, 기동 중 readiness, RAG API에서 모델 Service까지의 통신을 순서대로 확인한다. 비용을 비교할 때는 GPU가 유휴 상태로 켜져 있던 시간도 포함한다.

| 관측값 | 어디에서 보는가 | 해석 |
| --- | --- | --- |
| 검색 p95, Recall@k | RAG API의 retrieval span, 오프라인 평가 | 검색 지연과 정답 근거 누락을 분리 |
| TTFT, TPOT | 스트리밍 호출에서 첫 토큰과 이후 토큰 | 첫 응답 대기와 생성 속도를 분리 |
| 대기 요청 수, KV cache 사용량 | vLLM의 Prometheus 지표 | 트래픽 증가 시 큐와 GPU 메모리 압박을 확인 |
| E2E p95, 인용 실패율 | 챗봇 API 전체 | 사용자 경험과 답변 계약 위반을 함께 관측 |

근거가 확인된 응답만 사용자에게 보여줘야 한다면 생성 결과를 버퍼링한 후 한 번에 반환한다. 이 경우 서버가 측정한 TTFT와 사용자가 본 첫 응답 시간은 서로 다른 지표다.

## CH13 · 프롬프트를 바꾸고 어떤 응답이 달라졌는지 확인하기

| 기록 | 예시 | 확인할 질문 |
| --- | --- | --- |
| 불변 버전 | `runbook-answer/v2` | 평가한 템플릿을 다시 로드할 수 있는가? |
| 운영 label | `production → v2` | 지금 운영 요청에 어떤 버전을 제공하려는가? |
| 응답 trace | `prompt_version=2, index_version=runbooks-1` | 이 요청이 실제로 사용한 버전은 무엇인가? |
| 승격 기록 | `v1 → v2`, eval run ID, Git SHA, 승인자, 시각 | 누가 어떤 근거로 운영 대상을 바꿨는가? |

Langfuse에서 `staging`으로 후보를 꺼내 비교하고, 운영 요청은 `production` label로 조회한다. generation span에는 **조회 결과로 받은 프롬프트 객체**를 연결해 이름과 버전을 남긴다. MLflow Prompt Registry의 alias도 버전을 가리키는 방식으로 운영할 수 있다. 스터디의 Langfuse 실험에서는 복제본마다 SDK 캐시 시점이 달라 label 이동 이후에도 응답 버전이 섞였다. 승격이나 롤백의 완료 여부는 **복제본별 응답 trace가 목표 버전으로 수렴했는지**로 판단한다. 긴급 차단에 버전 혼재가 허용되지 않으면 버전 고정과 통제된 롤아웃을 설계에 포함한다.

### 평가와 배포

1. **검색 기준을 고정한다.** 평가 질문마다 기대 근거 ID를 붙인다. 정답 근거가 없던 질문은 별도로 모아 보류 동작을 평가한다.
2. **동일한 조건에서 프롬프트만 바꾼다.** 모델·색인·검색 설정을 고정하고 같은 질문을 v1/v2에 넣는다. 인용 누락·허용 목록 밖 인용은 코드로 검사한다. 인용한 문서가 답변의 주장까지 뒷받침하는지는 사람이 읽거나 근거 충실도 평가로 확인한다.
3. **소량 트래픽부터 반영한다.** 후보의 검색·생성 결과와 토큰·지연을 비교하고 평가 실행 ID를 승격 기록에 남긴다. 인용 실패나 지연이 허용 범위를 넘으면 승인된 조합으로 되돌리고 응답별 실제 버전을 확인한다.

| 질문 유형 | 예시 | 평가 |
| --- | --- | --- |
| 직접 질의 | GPU Pod가 Pending이면 무엇을 먼저 확인해? | RUN-01 검색 여부, 첫 점검 항목 정확성 |
| 근거 없음 | 출장비 한도는 얼마야? | 답변 보류 및 빈 인용 |
| 비슷한 장애 | Service에서 연결이 안 되는데 Ready endpoint가 없어 | RUN-02 검색 여부, RUN-01과 혼동 여부 |
| 변경 회귀 | 동일 질문을 v1과 v2에 반복 | 인용 누락, 근거 충실도, 출력 토큰과 지연의 변화 |

운영에서는 사용자 원문과 문서 본문을 로그에 기본 저장하는 대신 trace ID와 버전, 문서 ID를 남긴다. 시맨틱 캐시를 도입할 경우 권한 범위·색인·프롬프트 버전을 캐시 키에 반영해 과거 답변이 승격 후 다시 노출되는 문제를 줄인다.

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

## 참고 자료

- [CH12 · Designing LLM-powered systems](https://devlos.tistory.com/152)
- [CH13 · Production LLM system design](https://devlos.tistory.com/153)
- [프롬프트 label 이동과 응답별 버전 실험](https://sirzzang.github.io/MLOps-ML-Platform-Engineering-13-01-01-Prompt-Label-Response-Version/)
- [프롬프트 승격과 기록 위치](https://sirzzang.github.io/MLOps-ML-Platform-Engineering-13-01-02-Prompt-Promotion-Record/)
- [EKS·KServe·vLLM 기반 RAG 구축 사례](https://velog.io/@sejkim/6%EC%A3%BC%EC%B0%A8-EKS%EC%97%90-LLM-RAG-%EC%98%AC%EB%A6%AC%EA%B8%B0-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EB%B3%B4%ED%98%B8%EB%B2%95%EC%9D%84-%EA%B7%BC%EA%B1%B0%EB%A1%9C-%EB%8B%B5%ED%95%98%EB%8A%94-QA-%EB%A7%8C%EB%93%A4%EA%B8%B0)
- [vLLM OpenAI 호환 서버](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/)
- [AWS EKS 추론 워크로드](https://docs.aws.amazon.com/eks/latest/userguide/ml-realtime-inference.html)
- [MLflow Prompt Registry alias](https://mlflow.org/docs/latest/genai/prompt-registry/manage-prompt-lifecycles-with-aliases/)
