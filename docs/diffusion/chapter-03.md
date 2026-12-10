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
