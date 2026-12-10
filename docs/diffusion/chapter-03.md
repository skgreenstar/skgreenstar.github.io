---
title: CH 03 · Flow Matching · Rectified Flow
---
# CH 03 · Flow Matching · Rectified Flow

DDPM은 noise, Score Matching은 score, Flow Matching은 velocity를 예측한다. 노이즈 분포를 데이터 분포로 운반하는 속도장을 학습하는 것이 핵심이다.

::: tip 학습 목표
각 섹션의 핵심 질문에 자신의 말로 답할 수 있도록 공부한다. 수식은 먼저 입출력과 역할을 이해한다.
:::

## 1. 학습 로드맵

| 섹션 | 학습 우선순위 |
|---|---|
| Motivation | ★★★ |
| Flow Matching | ★★★★★ |
| Training — Conditional Flow Matching | ★★★★★ |
| Inference | ★★★★★ |
| Rectified Flow | ★★★★★ |
| Discussion | ★★★★★ |

## 2. Motivation

노이즈에 해당하는 점들을 실제 데이터 분포로 옮기고 싶다. 이 강의에서는 t=0이 noise, t=1이 clean data라는 점에 주의하자.

## 3. Flow Matching

![Trajectory와 분포 이동](/diffusion/ch03-flow.svg)

| 개념 | 의미 | 비유 |
|---|---|---|
| Trajectory | 한 샘플의 경로 | 자동차 한 대 |
| Flow | 초기점별 이동을 정의하는 매핑 | 모든 자동차의 움직임 |
| Probability path | 시간별 확률분포 | 교통 밀도 지도 |
| Velocity | 특정 시간과 위치의 이동 방향과 속도 | 이동 지시 |

$$
\frac{dx_t}{dt}=u_t(x_t)
$$

$$
\partial_t p_t(x)=-\nabla\cdot(p_t(x)u_t(x))
$$

한 샘플은 ODE로, 전체 분포는 연속방정식으로 설명한다. Score는 밀도의 기울기이며 velocity와 일반적으로 같지 않다.

## 4. Training — Conditional Flow Matching

전체 분포의 실제 velocity를 직접 구하기 어렵다. 그래서 계산 가능한 조건부 경로를 학습한다.

$$
x_t=(1-t)x_0+tx_1,\qquad u=x_1-x_0
$$

$$
\mathcal L_{\rm CFM}=\mathbb E\|u_\theta(x_t,t)-(x_1-x_0)\|^2
$$

![CFM 학습 구조](/diffusion/ch03-train.svg)

조건부 경로가 직선이어도 주변 velocity를 학습한 실제 생성 경로가 반드시 직선인 것은 아니다.

## 5. Inference

랜덤 노이즈에서 출발하고 모델의 velocity를 ODE solver로 적분한다.

$$
x_{t+\Delta t}=x_t+u_\theta(x_t,t)\Delta t
$$

![Velocity 예측 및 Euler 갱신](/diffusion/ch03-infer.svg)

모델이 다음 상태를 직접 생성하는 것이 아니라 이동 속도를 예측한다.

## 6. Rectified Flow

독립적으로 연결한 noise–data 쌍의 경로가 교차하면 실제 학습된 궤적은 휘어질 수 있다. Reflow는 기존 모델로 noise와 생성 결과를 짝지어 다시 학습하면서 생성 궤적을 직선에 가깝게 만드는 방법이다.

![Reflow 구조](/diffusion/ch03-reflow.svg)

## 7. Discussion

직선에 가까운 궤적은 큰 시간 간격의 Euler solver를 사용할 여지를 준다. 강의에서는 Reflow를 보통 1~2회 수행하고 오류 누적 가능성에 주의한다고 설명한다. 빠른 생성과 품질의 trade-off가 존재한다.

## 심화 이해 · Flow Matching의 실체

### 점 하나는 픽셀 하나가 아니다

![분포를 옮기는 속도장](/diffusion/ch03-flow.svg)

강의에서 2차원 공간에 그리는 점 하나는 전체 이미지 또는 latent tensor 한 개를 추상화한 것이다. 실제 이미지 공간은 매우 고차원이다. 여러 점의 집합이 확률분포를 표현한다.

| 개념 | 구분 |
|---|---|
| Trajectory $x_t$ | 한 샘플이 지나가는 시간별 상태 |
| Flow $\psi_t(x_0)$ | 각 초기점에 대해 시간별 위치를 주는 매핑 |
| Probability path $p_t$ | 각 시간에서의 전체 분포 |
| Vector field $u_t(x)$ | 현재 시간과 위치에서 이동해야 할 방향 및 속도 |

### 연속방정식은 왜 필요한가?

한 점의 이동을 알면 모든 점의 집합도 변화한다. 작은 영역에 확률 질량이 들어오면 밀도가 증가하고 밖으로 나가면 감소한다. 따라서 전체 분포의 시간 변화는 밀도와 속도의 곱의 divergence로 표현된다.

$
\partial_t p_t=-\nabla\cdot(p_t u_t)
$

이 식은 probability mass conservation을 표현한다. 생성 모델의 목표는 초기 분포를 목표 분포로 운반하는 velocity를 배우는 것이다.

### FM에서 CFM으로 넘어가는 이유

전체 데이터 분포의 marginal velocity를 직접 계산할 수 없다. 그러나 특정 noise–data 쌍을 알면 간단한 조건부 경로를 구성할 수 있다.

직선 보간 예시: noise 값 1, data 값 5를 선택하면 $t=0.25$에서 $x_t=2$이고 정답 속도는 4이다. 모델 입력은 현재 상태 2와 시간 0.25이다. 모델이 3을 예측하면 이 한 성분의 제곱오차는 1이다.

![조건부 속도 학습](/diffusion/ch03-train.svg)

중요한 것은 CFM의 conditional이라는 말이 반드시 사용자 텍스트 조건이라는 뜻이 아니라는 점이다. 여기서는 경로를 구성하는 데이터 샘플 등의 조건을 뜻한다. 텍스트 조건도 별도로 추가할 수 있다.

조건부 probability path를 생성하는 conditional vector field들을 적절한 posterior 가중 평균으로 합치면 marginal vector field가 된다. 강의에서는 FM과 CFM의 손실이 모델 파라미터에 대해 같은 gradient를 갖도록 연결한다. 따라서 계산 가능한 조건부 목표를 학습해 전체 분포를 운반하는 속도장을 근사할 수 있다.

### 학습과 생성의 구체적인 차이

| 과정 | 학습 | 추론 |
|---|---|---|
| Noise | 있음 | 있음 |
| 목표 이미지 | 있음 | 없음 |
| 중간 상태 | 직접 보간 | 이전 예측으로 계산 |
| 정답 velocity | 계산 가능 | 알 수 없음 |
| 목적 | MSE 최소화 | ODE 적분 |

Euler 예시: 현재 상태가 2, 모델 속도가 3, 시간 간격이 0.1이면 다음 상태는 2.3이다. 다음 스텝에서는 새로운 상태와 시간에서 velocity를 다시 예측한다.

![ODE 기반 추론](/diffusion/ch03-infer.svg)

### Reflow에서 왜 다시 학습하는가?

독립적으로 짝지은 noise와 data의 직선들이 서로 다른 속도 목표를 만드는 위치에서 만나면, 모델은 하나의 평균적인 속도장을 학습한다. 그러므로 개별 학습 쌍의 직선과 실제 적분 궤적은 다를 수 있다.

![Reflow 전후의 개념적 경로](/diffusion/ch03-reflow.svg)

1. 기존 모델로 초기 noise에서 생성 결과를 얻는다.
2. 같은 noise와 생성 결과를 새 학습 쌍으로 만든다.
3. 새 쌍의 직선 보간 속도를 이용해 모델을 재학습한다.

경로가 직선에 가까워지면 작은 스텝을 많이 사용하지 않고도 근사할 여지가 커진다. 단, 정확한 직선이나 one-step 생성을 보장하는 것은 아니다. 강의 Discussion에서는 재학습을 지나치게 반복할 경우 오류 누적에 주의한다.

### CH 1~3 비교

| 방식 | 예측 | 생성 시 상태 변화 |
|---|---|---|
| DDPM | Noise | reverse sampler |
| Score Matching | Score | Langevin / reverse SDE / PF-ODE |
| Flow Matching | Velocity | ODE solver |

::: details 심화 Q. 직선 보간으로 학습했는데 왜 실제 생성 경로가 휘어지는가?
개별 조건부 쌍의 velocity와 여러 쌍에서 학습한 marginal velocity가 같지 않기 때문이다. 실제 추론은 모델이 추정한 marginal velocity를 적분한다.
:::

## 핵심 키워드 총정리

| 개념 | 한 줄 정의 |
|---|---|
| Trajectory | 개별 샘플 이동 경로 |
| Velocity | 분포를 이동시키는 벡터장 |
| CFM | 계산 가능한 조건부 속도 학습 |
| Euler | 현재 속도로 상태 갱신 |
| Reflow | 생성한 쌍을 이용한 경로 재학습 |

## 서술형 복습

::: details Q1. Score와 Velocity 차이는?
Score는 로그 밀도의 기울기, velocity는 분포를 운반하는 벡터장이다.
:::

::: details Q2. 왜 CFM인가?
주변 속도장을 직접 계산하기 어려워 조건부 속도를 정답으로 사용한다.
:::

::: details Q3. 직선 보간의 속도는?
x1 − x0이다.
:::

::: details Q4. Reflow 목적은?
생성 경로를 더 곧게 만들어 적은 solver 단계로 생성하기 위해서다.
:::

## 원 논문과 실제 생성 이미지

[Flow Matching 논문](https://arxiv.org/abs/2210.02747) · [Rectified Flow 공식 프로젝트 및 생성 결과](https://www.cs.utexas.edu/~lqiang/rectflow/) · [논문](https://arxiv.org/abs/2209.03003)

출처: Stanford CME 296 Lecture 3, [공식 강의 사이트](https://cme296.stanford.edu/). 자체 학습용 설명과 도식이며 우선순위는 확정된 출제 범위가 아니다.
