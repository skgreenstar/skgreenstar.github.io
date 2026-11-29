---
description: "Q·K·V와 causal mask부터 디코더 블록, vLLM의 KV cache까지."
editLink: false
---

# 어텐션과 트랜스포머 구조

[6주차 학습 정리](/ml-platform/study-week-06)

RAG API가 GPU 장애 런북을 찾아 모델에 전달한 다음, 모델 안에서는 무슨 일이 일어날까? 검색은 문서 후보를 고른다. 어텐션은 **모델에 이미 들어온 토큰** 사이에서 어떤 정보를 현재 위치의 표현에 섞을지 계산한다. 이 경계를 알면 정답 문서가 입력에서 빠진 경우와, 입력에 있는 문서를 바탕으로 모델이 잘못 답한 경우를 구분할 수 있다.

## Q·K·V는 같은 입력에서 어떻게 나뉘나

![Q와 K로 점수를 만들고 V를 가중합하는 어텐션 흐름](/ml-platform/diagrams/week06-attention-qkv.svg)

층에 들어오는 토큰 표현을 $X$라 하면, 같은 $X$에 각각 학습된 행렬을 곱해 $Q=XW_Q$, $K=XW_K$, $V=XW_V$를 만든다. 현재 토큰의 **Query**와 각 토큰의 **Key**를 내적해 점수를 만든다. 행별 softmax로 점수를 가중치로 바꾼 뒤 **Value**를 그 비율로 섞는다.

$$
\operatorname{Attention}(Q,K,V)=
\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V
$$

$d_k$는 한 head의 Key 차원이다. 차원이 커질수록 내적 크기가 커져 softmax가 한쪽으로 쏠리기 쉬워, 제곱근으로 나눠 점수 규모를 조절한다. $M$은 볼 수 없는 위치를 제거하는 마스크다. [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

### 숫자로 한 번 따라가 보기

세 위치에 대한 **스케일링 후 점수**가 `[1, 0, 3]`이고 세 번째가 미래 위치라고 하자. 마스크를 적용하면 `[1, 0, −∞]`, softmax 결과는 약 `[0.731, 0.269, 0]`이다. 예시 Value가 각각 `[2, 0]`, `[0, 1]`, `[9, 9]`라면 결과는 약 `[1.462, 0.269]`다. 원래 점수가 가장 높았던 세 번째 위치도 마스크 이후에는 결과에 기여하지 않는다.

### Multi-head에서는 무엇이 늘어나나

여러 head가 각자의 Q·K·V 투영으로 같은 토큰 열을 읽는다. head마다 만들어진 문맥 벡터를 이어 붙이고 출력 투영으로 원래 모델 차원에 맞춘다. head별로 서로 다른 패턴이 나타날 수 있다. 어텐션 가중치만으로 답변이 특정 문서에 근거했다는 사실을 확정하기 어려우므로, RAG 응답의 출처는 전달 문서와 답변을 따로 대조한다.

## Causal mask는 왜 삼각형인가

![Query 행과 Key 열에서 대각선과 그 아래의 위치만 허용하는 causal mask](/ml-platform/diagrams/week06-causal-mask.svg)

세 번째 위치는 첫 번째부터 세 번째까지만 볼 수 있다. 학습할 때는 전체 문장을 넣더라도 각 위치는 자신에게 허용된 앞 문맥으로 **다음 토큰**을 예측한다. 여러 위치의 학습 손실을 한 번의 순전파에서 계산할 수 있다. 생성할 때는 다음 토큰이 아직 정해지지 않았으므로 하나를 만든 뒤 그 토큰을 다음 입력에 이어 붙인다. 많은 요청을 묶어 처리할 수 있어도 한 응답 속 토큰의 의존 관계는 유지된다.

## 트랜스포머 구조에서 어텐션은 어디에 있나

![토큰 임베딩, 디코더 블록 스택, LM head와 블록 내부 Attention·MLP 잔차 연결](/ml-platform/diagrams/week06-decoder-block.svg)

그림은 생성형 LLM에서 흔히 보는 **Pre-Norm 디코더 블록**의 예다. 임베딩이 토큰 ID를 벡터로 바꾸면, 각 블록은 정규화된 입력에서 어텐션을 계산하고 원래 입력에 더한다. 이어서 각 위치의 벡터를 MLP로 변환해 앞 단계 출력에 다시 더한다. 어텐션은 **위치 사이**의 정보를 섞고, MLP는 **각 위치 내부**의 표현을 변환한다. 블록을 여러 번 통과한 뒤 LM head가 각 위치의 벡터를 어휘별 logit으로 변환한다. 생성 시 마지막 위치의 logit에서 다음 토큰을 선택한다.

순서 정보도 필요하다. 예를 들어 RoPE 계열 모델은 Q와 K에 위치에 따른 회전을 적용해 내적이 상대 위치의 영향을 받게 한다. 원 논문의 사인·코사인 위치 인코딩과 현대 모델의 RoPE는 적용 위치가 다르다.

| 구조 | 정보를 읽는 방식 | 대표 용도 |
| --- | --- | --- |
| Encoder-only | 입력 안에서 양방향 self-attention | 분류, 문장 표현, 임베딩 모델 |
| Encoder-decoder | 디코더의 causal self-attention과 인코더 출력에 대한 cross-attention | 번역, 입력에서 출력 문장 생성 |
| Decoder-only | 단일 토큰 열에 causal self-attention | 챗봇, 코드 생성, RAG 답변 생성 |

원 논문의 번역 모델은 Encoder-decoder다. 이 글의 런북 챗봇은 Decoder-only를 가정한다. 외부에서 검색한 문서를 질문과 함께 프롬프트에 붙이므로, 답변 생성기가 문서를 읽는 동작은 같은 토큰 열 안의 self-attention으로 볼 수 있다.

## 같은 구조가 vLLM의 지연과 어떻게 연결되나

| 처리 시점 | 모델이 하는 일 | 운영에서 보는 값 |
| --- | --- | --- |
| Prefill | 프롬프트를 처리하고 각 레이어의 K·V를 저장 | 입력 토큰 수, 첫 토큰 지연 |
| Decode | 현재 토큰의 Query로 캐시된 K·V를 참조하고 새 K·V를 추가 | 후속 토큰 간격, 출력 토큰 수 |
| 동시 요청 증가 | 여러 요청의 토큰을 같은 단계에 묶어 처리 | 대기열, KV cache 사용량, p95 지연 |

KV cache는 이전 토큰의 K·V를 재사용한다. 새 Query가 과거 위치에 줄 가중치는 토큰마다 다시 계산한다. 전체 문맥에 어텐션하는 설정에서는 입력이 길수록 Prefill의 어텐션 계산과 저장할 K·V가 늘고, Decode에서 조회할 K·V도 늘 수 있다. 검색 청크를 추가할 때는 정답 근거가 실제로 더 자주 포함되는지와 지연이 얼마나 달라지는지를 함께 본다. [Hugging Face KV cache 설명](https://huggingface.co/docs/transformers/en/cache_explanation)

[vLLM·EKS 서빙에서 TTFT와 Decode 지연 보기](/ml-platform/week06-vllm-serving)
