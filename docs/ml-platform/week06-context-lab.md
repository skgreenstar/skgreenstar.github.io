---
description: "순위는 그대로 두고 입력 예산만 바꿔 근거 누락을 재현."
editLink: false
---

# 실습 · 검색 성공과 컨텍스트 실패

[6주차 학습 정리](/ml-platform/study-week-06)

사용자 질문은 “GPU 파드가 Pending일 때 첫 확인 항목은?”이다. 검색 후보에 정답인 `RUN-01`이 들어 있어도, 앞에 있는 Service 런북이 입력 예산을 차지하면 모델에 정답 근거가 전달되지 않는다. 이 실습은 그 차이를 재현한다.

## 고정 검색 결과에서 예산만 바꾸기

아래 코드를 `context_lab.py`로 저장해 `python context_lab.py`로 실행한다. 후보 순위는 고정했고, 입력 예산을 설명하기 위해 공백 단어 수를 사용했다. 실제 모델에서는 채팅 템플릿이 적용된 입력을 모델 토크나이저로 계산하고 출력 예산도 확보한다.

~~~python
candidates = [
    ("RUN-02", "Service selector와 Readiness를 확인한다."),
    ("RUN-01", "GPU 파드가 Pending이면 FailedScheduling 이벤트를 확인한다."),
]
expected = "RUN-01"

def measure(word_budget):
    remaining = word_budget
    sent = []
    for doc_id, text in candidates:
        words = len(text.split())
        if words <= remaining:
            sent.append(doc_id)
            remaining -= words
    return {
        "hit_at_2": expected in {doc_id for doc_id, _ in candidates},
        "context_hit": expected in sent,
        "sent": sent,
    }

low = measure(6)
high = measure(20)
assert low == {"hit_at_2": True, "context_hit": False, "sent": ["RUN-02"]}
assert high == {"hit_at_2": True, "context_hit": True, "sent": ["RUN-02", "RUN-01"]}
print("6 words:", low)
print("20 words:", high)
~~~

## 로컬 실행 결과

| 입력 예산 | 상위 2개에 정답 근거 | 실제 모델 입력에 정답 근거 | 전달 문서 |
| --- | --- | --- | --- |
| 6단어 | 포함 | 누락 | RUN-02 |
| 20단어 | 포함 | 포함 | RUN-02, RUN-01 |

검색 결과는 두 번 모두 같았다. 6단어 조건에서는 검색 hit가 그대로인데 입력의 근거가 사라졌다. 사이즈 제한을 늘리는 방법 외에도, 검색 후 증상 기준으로 재정렬하거나 근거를 유지한 채 청크를 줄이는 방법을 비교할 수 있다. 다음 실험에서는 한 번에 한 조건을 바꾸고 근거 포함 여부와 입력 길이를 함께 기록한다.
