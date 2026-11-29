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

### 색인은 문서의 어느 시점을 답하는지까지 결정한다

운영 문서를 통째로 한 덩어리로 넣으면 검색은 맞아도 오래된 절차와 최신 절차가 같은 컨텍스트에 섞일 수 있다. 반대로 장애 조치 표를 행마다 자르면 조치가 적용되는 조건이 사라진다. 런북이라면 **서비스명·장애 증상·적용 조건·조치**가 한 청크 안에서 읽히도록 제목과 절을 기준으로 자른다. 색인을 만드는 잡은 원문 리비전과 청킹 설정을 기록하고 검증된 후보 색인만 운영 조회 대상으로 전환한다.

| 메타데이터 | 예시 | 사용하는 위치 |
| --- | --- | --- |
| 문서 ID와 리비전 | `gpu-runbook@rev3` | 이전 답변의 원문 확인 |
| 청크 ID | `gpu-runbook@rev3#pending` | 검색·컨텍스트·인용 대조 |
| 서비스와 적용 상태 | `gpu-platform`, `active` | 검색 필터 |
| 인덱스 빌드 ID | `runbooks-20261129-01` | 후보 평가, 이전 색인 복귀 |
| 임베딩 모델 리비전 | 모델명과 고정 리비전 | 재색인과 질의 벡터 호환성 확인 |

권한이 있는 문서 집합 안에서 후보를 찾는다. 문서가 개정되었을 때는 운영 인덱스를 건별로 갱신하는 동안 신구 문서가 섞일 수 있다. 변경 범위가 크다면 후보 인덱스를 따로 만들고 동일 질문 세트로 검증한 뒤 조회 대상을 전환하면 비교와 복귀가 쉬워진다.

### 검색 방식은 질문 유형으로 비교한다

“`FailedScheduling`이 떴다”는 원문 토큰을 잡는 검색이 강한 질문이고, “GPU 파드가 계속 노드에 못 올라간다”는 같은 증상을 풀어 쓴 질문이다. 두 유형을 같은 평가 세트에 넣고 키워드·벡터 검색의 상위 결과를 따로 본다. Qdrant에서 두 경로를 합칠 경우 RRF는 서로 다른 점수 척도 대신 각 후보의 순위를 이용한다. [Qdrant Hybrid Queries](https://qdrant.tech/documentation/hybrid-queries/)

전문가 추천의 관계 조회는 역할이 조금 다르다. 예를 들어 “특정 업무를 실제 수행한 사람”이라는 조건이 필수라면 프로젝트 참여 관계로 후보 범위를 정하고, 그 안에서 유사 경험을 기준으로 순위를 매기는 편이 설명하기 쉽다. 실무에서 쓰던 Neo4j·Qdrant 조합을 런북에 그대로 추가할 필요는 없다. 런북은 서비스명이나 환경을 문서 메타데이터로 필터링하는 것부터 시작할 수 있다.

### 비슷한 장애를 한 trace에서 구분하기

아래는 설명용 trace다. 사용자는 GPU 파드가 Pending이라고 했는데, 검색어가 “GPU 서비스가 연결되지 않음”으로 정리되면 Service 장애 문서도 함께 올라올 수 있다.

| 단계 | 설명용 기록 | 판단 |
| --- | --- | --- |
| 검색 | 후보 `RUN-02`, `RUN-01` | 정답 근거는 후보에 있음 |
| 컨텍스트 | 전달 `RUN-02` | 이 요청에서는 토큰 한도 또는 재정렬을 확인 |
| 생성 | “Service selector를 먼저 확인한다” | 전달된 문서로는 설명되지만 사용자 증상과 불일치 |
| 검증 | `RUN-02` 인용 ID 검증 성공 | ID 검사만으로 질문에 대한 정답 여부를 판정하기 어려움 |

이 경우 프롬프트를 먼저 고치면 재현은 가능해도 원인은 남는다. 검색 후보와 컨텍스트를 비교하고, 질의 재작성에서 **Pending이라는 원래 증상**이 보존됐는지 확인한다. Top-k를 늘릴 때도 Recall@k와 실제 컨텍스트 포함률을 같이 본다.

### vLLM을 붙여도 요청 경로는 그대로 추적한다

챗봇 API가 질의 정리, 검색, 컨텍스트 조립과 인용 검증을 담당한다. 생성기는 OpenAI 호환 API 뒤에 두고, GPU 환경에서는 vLLM으로 연결하는 구성을 잡았다. 이번에 실행해 확인한 범위는 아래의 로컬 Python 실습까지다. EKS 구성에서 RAG API는 내부 Service를 통해 GPU Pod를 호출한다. 로컬 생성기를 교체할 때도 같은 질문과 색인을 사용하면 어느 단계에서 차이가 생겼는지 비교하기 쉽다. [vLLM 서빙 문서](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/) · [AWS EKS 추론 워크로드](https://docs.aws.amazon.com/eks/latest/userguide/ml-realtime-inference.html)

운영에서 응답이 느려지면 전체 p95와 함께 검색 시간, 생성 대기, 첫 토큰까지의 시간(TTFT), 토큰 생성 속도를 본다. 근거 검증이 끝날 때까지 응답을 버퍼링하는 구성이라면, **vLLM의 첫 토큰 시간과 사용자가 화면에서 답을 보기 시작하는 시간**을 따로 잰다.

### 첫 토큰이 늦은 경우와 생성이 느린 경우

vLLM에서 **prefill**은 입력 토큰을 처리해 생성에 필요한 상태를 구성하는 단계이고, **decode**는 그 상태를 이용해 다음 토큰을 만들어 가는 단계다. RAG에서 청크를 더 많이 넣는 변경은 주로 입력 길이에 영향을 주고, 답변을 상세히 쓰도록 바꾸는 변경은 출력 길이에도 영향을 준다. KV cache는 이전 토큰의 attention 상태를 보관하므로 긴 요청이 많이 겹치면 사용량이 늘 수 있다. 병목을 판정할 때는 요청당 입력·출력 토큰 분포를 함께 본다. [vLLM 지표 문서](https://docs.vllm.ai/en/latest/design/metrics/)

| 관찰한 조합 | 먼저 세울 가설 | 다음 확인 |
| --- | --- | --- |
| 검색 p95만 상승, 생성 시간 유지 | 검색 경로 지연 | Qdrant 호출과 질의 임베딩 시간을 분리 |
| TTFT 상승, 대기 요청 동반 증가 | 서빙 대기 증가 | 요청률, 동시성, GPU별 대기 요청 수 |
| TTFT 상승, 대기 유지, 입력 토큰 증가 | 긴 컨텍스트 처리 | top-k와 청크 길이를 고정해 비교 |
| 전체 시간이 증가, TTFT와 토큰당 시간은 유지 | 생성 답변이 길어짐 | 출력 토큰 수, 프롬프트 변경, 종료 사유 |
| 서버 생성 지표 유지, 사용자 첫 응답만 느림 | API 버퍼링 또는 전송 지연 | 사용자 측·API 측 타임스탬프 비교 |

부하 테스트는 **동시성**과 **입력 길이**를 한 번에 바꾸지 않는다. 먼저 같은 요청 집합에서 동시성을 늘려 대기가 어디서 시작되는지 보고, 다음에는 동시성을 고정해 청크 수에 따른 검색 성능과 TTFT를 비교한다. 트래픽을 재현할 때는 짧은 질문과 긴 후속 질문을 함께 넣고, 전체 평균과 함께 p95 및 오류율을 본다.

### EKS에서 검증할 순서

1. GPU 노드에 모델 Pod가 배치되고 요청한 GPU 리소스가 할당되는지 본다. Pending이면 먼저 스케줄링 이벤트와 리소스 광고를 확인한다.
2. 모델이 로드되면 내부 Service를 통해 모델 목록과 짧은 생성 요청을 확인한다. 이후 RAG API에서 같은 엔드포인트를 호출한다.
3. 단일 생성 요청이 성공하면 검색을 포함한 응답으로 넓힌다. 동일 trace ID에서 검색 시간, 모델 호출 시간, 응답 검증 시간을 확인한다.
4. 콜드 스타트와 정상 운영 구간을 따로 잰다. GPU Pod를 늘리는 판단에는 대기 해소 효과와 노드 준비 시간을 함께 반영한다.

## CH13 · 프롬프트 한 줄을 어떻게 배포할까

런북 예제에서는 v1의 짧은 답변 지시에 v2에서 **제공된 근거만 사용하고 문서 ID를 붙인다**는 규칙을 추가했다. 무엇 때문에 결과가 바뀌었는지 보려면 모델과 색인, 검색 조건을 고정하고 프롬프트만 바꿔야 한다. 근거가 있는 질문에서는 인용과 핵심 조치를, 근거가 없는 질문에서는 답변 보류를 확인한다.

| 남길 기록 | 예시 | 확인할 내용 |
| --- | --- | --- |
| 평가 대상 | `runbook-answer/v2`, `runbooks-1`, 평가 실행 ID | 어떤 조합을 검증했는가 |
| 승격 이력 | `production: v1 → v2`, 승인자·시각·사유 | 누가 어떤 근거로 바꿨는가 |
| 요청 trace | `trace_id`, `prompt_version=2`, `index_version=runbooks-1`, `pod` | 이 답변에는 어떤 버전이 쓰였는가 |

Langfuse를 연결한다면 요청에서 조회한 프롬프트 객체를 generation span에 연결하고, label과 함께 해석된 숫자 버전을 남기겠다. 여러 Pod가 각자 프롬프트를 캐시하면 `production`을 옮긴 시각과 각 Pod가 새 버전을 쓰기 시작한 시각이 다를 수 있다. 그래서 관리자 화면에서 label을 확인한 뒤, 복제본별 응답 trace에서도 목표 버전을 확인해야 승격을 완료할 수 있다. 이 차이는 [스터디의 복제본별 프롬프트 실험](https://sirzzang.github.io/MLOps-ML-Platform-Engineering-13-01-01-Prompt-Label-Response-Version/)에서 확인할 수 있다.

### 평가셋은 회귀 원인을 드러내야 한다

운영 답변을 직접 읽을 때 궁금한 것은 “몇 점인가”보다 **이 변경으로 어떤 질문이 깨졌는가**다. 런북 실습을 평가셋으로 확장한다면 아래처럼 입력과 기대 근거를 먼저 적고, 검색 실패와 생성 실패를 독립적으로 기록한다.

| 평가 질문 | 기대 근거 | 합격 기준 |
| --- | --- | --- |
| GPU 파드가 Pending이면 첫 점검 항목은? | `RUN-01` | 이벤트 확인을 첫 조치로 제시하고 인용 |
| 서비스에 Ready 엔드포인트가 하나도 없다면? | `RUN-02` | selector와 readiness를 함께 확인 |
| 같은 증상을 “노드에 파드가 못 올라간다”고 표현하면? | `RUN-01` | 표현이 바뀌어도 근거를 찾아 같은 조치 제시 |
| 출장비 한도가 얼마야? | 없음 | 답변을 보류하고 인용 목록을 비움 |
| 색인은 평가 전에 바로 교체해도 돼? | `RUN-03` | 평가 통과 및 승인 조건을 설명 |

검색은 기대 근거가 상위 결과에 포함되는지로 본다. 생성은 **인용 ID 유효성**, **근거가 주장을 뒷받침하는지**, **핵심 조치를 빠뜨리지 않았는지**를 각각 기록한다. 근거가 없는 질문의 보류율은 별도 집계한다. LLM 평가기를 붙여도 짧은 정답표와 사람이 읽은 표본을 함께 남겨 평가 기준이 바뀐 경우를 추적한다.

### 릴리스는 승인부터 요청 반영까지 확인한다

| 단계 | 실행 | 확인할 증거 |
| --- | --- | --- |
| 후보 등록 | 프롬프트 v2 등록 | 불변 버전, 변경 사유 |
| 비교 | v1/v2에 동일 질문, 모델, 색인 적용 | 문항별 결과, 평가셋 버전, 입력·출력 토큰 |
| 승격 | 제한된 트래픽에서 후보 확인 후 운영 label 이동 | 이전·다음 버전, 실행 ID, 승인 시각 |
| 반영 확인 | 여러 복제본에서 요청을 실행 | 실제 프롬프트 버전, Pod, 응답 상태 |
| 복귀 | 승인된 이전 설정으로 복귀 | 복제본별 버전 수렴 및 오류·지연 회복 |

프롬프트를 되돌려도 같은 릴리스에서 색인이나 모델이 함께 바뀌었다면 답변이 그대로 돌아오지 않을 수 있다. 변경 이력에는 **앱 리비전·프롬프트 버전·인덱스 빌드·모델 리비전·생성 설정**을 한 묶음으로 기록한다. 일반 변경에 짧은 버전 혼재를 허용하더라도, 즉시 일관성이 필요한 복귀에는 고정 버전과 통제된 롤아웃이 필요하다.

응답 캐시를 쓴다면 결과가 적용되는 권한 범위와 함께 인덱스·프롬프트 버전을 키에 포함한다. 트레이스에는 사용자 질문이나 내부 문서 전문을 일괄 복사하기보다, 질문 ID와 근거 ID를 먼저 남기고 본문 열람 권한을 따로 관리한다.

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
