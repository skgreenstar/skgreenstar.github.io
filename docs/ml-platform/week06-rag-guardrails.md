---
description: "검색 전 문서 권한, 입력·출력 가드레일과 근거 검증을 연결한다."
editLink: false
---

# RAG 권한과 가드레일

[6주차 학습 정리](/ml-platform/study-week-06)

전문가 추천에서 프로젝트 관계로 후보를 좁힌 것처럼, 문서 챗봇에서도 후보 범위가 답변을 결정한다. 팀 A와 팀 B가 같은 이름의 런북을 가지고 있을 때 팀 A 사용자에게 팀 B 문서가 넘어가면, 아무리 정확한 답이라도 서비스가 지켜야 할 권한을 위반한다. 챗봇 API는 **어떤 자료를 모델에 전달할지**와 **어떤 응답을 사용자에게 보낼지**를 각각 검사한다.

## 사용자 권한은 검색 전에 적용한다

| 확인 위치 | 적용 방식 |
| --- | --- |
| 요청 인증 | 서버에서 검증한 사용자 정보로 조직과 그룹을 해석한다. 요청 본문에 실린 그룹명으로 권한을 부여하지 않는다. |
| 검색 필터 | Qdrant의 dense·sparse 검색 각각에 테넌트, 활성 상태, 허용 그룹 조건을 적용한다. Neo4j를 함께 쓰는 경우에도 조회 경로에 동일한 범위가 적용되어야 한다. |
| 문서 조립 | 최종 전달 전에 권한과 문서 상태를 확인하고, ACL이 없는 청크는 기본 차단한다. |
| 출처 표시 | 사용자가 원문을 다시 열 때도 권한을 확인한다. 로그에는 기본적으로 문서 ID와 결과 상태를 남긴다. |

Qdrant의 payload filter는 데이터에 저장된 속성을 기준으로 후보를 제한한다. 필터에 쓰는 필드에는 적절한 payload index를 만들고, 실제 권한 검사는 앱에서 강제한다. [Qdrant Payload Filtering](https://qdrant.tech/course/beginners/module-2/payload-filtering/)

권한 변경은 재색인보다 먼저 반영되어야 할 수 있다. 원본 권한 저장소가 접근을 철회했다면 새 청크가 만들어지기 전에도 검색 결과를 모델에 전달하기 전에 재확인한다. 응답 캐시는 권한 범위와 정책 버전이 같은 요청에서만 재사용하고, 철회된 권한으로 만든 응답을 다시 제공하지 않도록 한다.

## 가드레일은 요청 경로의 단계마다 둔다

![인증과 권한 필터를 통과한 문서만 모델에 전달되고 출력 검증 결과에 따라 응답 또는 보류로 분기](/ml-platform/diagrams/week06-guardrails.svg)

### 권한과 가드레일이 서로 다른 질문에 답하는 이유

권한 검사는 사용자의 인증 정보와 문서 ACL을 비교해 **이 문서를 볼 수 있는지**를 결정한다. 검색 뒤 화면에서만 가리면 본문이 이미 모델 입력이나 검색 결과의 로그에 들어갈 수 있다. 검색 범위를 먼저 제한하고, 권한 변경이 색인보다 늦게 반영될 수 있으므로 입력 조립 전에 현재 권한을 재확인한다.

출력 가드레일은 **생성된 응답을 내보낼 조건을 충족했는지** 확인한다. 예를 들어 인용 ID가 실제 입력 목록에 있으면 형식 검사는 통과한다. 문서가 답변의 주장까지 뒷받침하는지는 별도 검사나 평가가 필요하다. 앞단에서 근거가 사라진 경우와 뒷단에서 답변 검증이 실패한 경우는 trace에서 각각 다른 상태로 남긴다.

| 단계 | 검사 | 실패할 때 |
| --- | --- | --- |
| 입력 | 본문 길이와 요청 형식, 필요시 민감정보 마스킹 | 검증 실패로 종료하거나 허용된 내용만 전달 |
| 컨텍스트 | 권한, 활성 리비전, 입력 토큰 예산 | 문서를 제외하고 근거가 비면 생성 생략 |
| 모델 호출 | 시스템 지시와 검색 문서를 구분하고, 검색 문서는 근거 데이터로 취급 | 모델이 요구한 추가 접근이나 도구 실행은 앱 정책으로 검사 |
| 출력 | 구조화된 필드, 인용 ID, 민감정보, 필요시 근거 충실도 | 사용자에게 보류 응답을 반환하고 원인은 trace에 기록 |

출력 검증은 최종 컨텍스트에 실제 전달한 ID를 기준으로 한다. ID가 맞더라도 답변이 다른 조치를 설명하면 문장 단위 근거 검토에서 실패할 수 있다. 답변 전체 검증이 필수인 경우에는 버퍼링 후 사용자에게 전달한다. 출처가 없을 때는 사용자에게 답을 구성할 근거가 부족하다고 안내하고, 권한 밖 문서의 존재 여부를 드러내지 않는다.

## 실습 · 테넌트가 다른 문서를 모델에 보내지 않기

아래 코드는 검색 결과와 생성 결과를 간단한 데이터로 대체한다. 런타임에서는 서버 인증 정보로 조건을 만들고 벡터 검색에도 사전 필터를 적용한다. 실습은 마지막 컨텍스트 검사와 인용 ID 검사의 동작을 재현한다.

~~~python
def authorized_context(chunks, tenant, groups):
    return {
        chunk["id"]: chunk["text"]
        for chunk in chunks
        if chunk["tenant"] == tenant
        and chunk["state"] == "active"
        and bool(groups.intersection(chunk.get("groups", ())))
    }


def response_status(context, citations, generated):
    if not context:
        return "no_evidence"
    if not generated.strip() or not citations or not set(citations) <= context.keys():
        return "validation_failed"
    return "accepted"


chunks = [
    {"id": "RUN-01", "tenant": "team-a", "state": "active",
     "groups": ["ops"], "text": "FailedScheduling 이벤트를 확인한다."},
    {"id": "RUN-02", "tenant": "team-b", "state": "active",
     "groups": ["ops"], "text": "다른 팀의 운영 문서"},
    {"id": "RUN-03", "tenant": "team-a", "state": "active",
     "text": "권한 메타데이터가 없는 문서"},
    {"id": "RUN-04", "tenant": "team-a", "state": "retired",
     "groups": ["ops"], "text": "폐기된 운영 절차"},
]
context = authorized_context(chunks, "team-a", {"ops"})
assert set(context) == {"RUN-01"}
assert authorized_context(chunks, "team-a", {"viewer"}) == {}
assert response_status(context, ["RUN-01"], "이벤트를 확인한다.") == "accepted"
assert response_status(context, ["RUN-02"], "조치를 확인한다.") == "validation_failed"
assert response_status(context, [], "조치를 확인한다.") == "validation_failed"
assert response_status({}, [], "") == "no_evidence"
print("권한 필터와 응답 검사 6개 통과")
~~~

테넌트가 다르거나 ACL이 누락됐거나 폐기된 문서는 컨텍스트에서 제외됐다. 사용자 그룹에 허용된 문서가 없으면 응답 상태는 `no_evidence`다. 인용 검사를 통과해도 문장의 근거 충실도는 별도 평가가 필요하다.
