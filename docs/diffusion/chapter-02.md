---
title: CH 02 · Score Matching · SDE
---
# CH 02 · Score Matching · SDE

1장이 노이즈를 예측했다면 2장은 확률 밀도가 증가하는 방향을 예측한다. 산의 경사를 알려주는 나침반처럼 이해하면 된다.

::: tip 학습 목표
각 섹션의 핵심 질문에 자신의 말로 답할 수 있도록 공부한다. 수식은 먼저 입출력과 역할을 이해한다.
:::

## 1. 학습 로드맵

| 섹션 | 학습 우선순위 |
|---|---|
| Motivation | ★★★ |
| Score estimation | ★★★★★ |
| Differential formulation | ★★★★★ |
| Training | ★★★★★ |
| Inference | ★★★★★ |
| Probability flows | ★★★★★ |

## 2. Motivation

$$
s(x)=\nabla_x\log p(x)
$$
Score는 로그 확률 밀도의 공간 기울기다. $p(x)=f(x)/Z$라면 미분할 때 정규화 상수 $Z$가 사라진다.

![Score의 방향](/diffusion/ch02-score.svg)

## 3. Score estimation

데이터의 실제 score를 알 수 없으므로 알려진 Gaussian perturbation의 조건부 score를 사용한다. 이것이 Denoising Score Matching(DSM)이다.

$$
q_\sigma(\tilde x|x)=\mathcal N(x,\sigma^2I),\quad
\nabla_{\tilde x}\log q_\sigma(\tilde x|x)=-\epsilon/\sigma
$$

NCSN은 여러 노이즈 수준에서 score를 추정한다. DDPM과도 연결된다.

$$
\nabla_{x_t}\log q(x_t|x_0)=-\epsilon/\sqrt{1-\bar\alpha_t}
$$

## 4. Differential formulation

이산 단계를 연속 시간의 SDE로 표현한다.

$$
dx=f(x,t)dt+g(t)dW
$$

Drift는 결정론적 이동, Diffusion은 확률적 변화다. VP SDE와 VE SDE는 서로 다른 노이즈 증가 규칙이다.

$$
dx=[f(x,t)-g(t)^2\nabla_x\log p_t(x)]dt+g(t)d\bar W
$$

역 SDE는 시간을 역방향으로 적분한다.

![Drift와 diffusion](/diffusion/ch02-sde.svg)

## 5. Training

$$
\mathcal L_{\rm DSM}=\mathbb E[\lambda_t\|s_\theta(x_t,t)-\nabla_{x_t}\log p(x_t|x_0)\|^2]
$$

실제 조건부 score와 신경망의 예측을 비교한다.

![DSM 학습 구조](/diffusion/ch02-train.svg)

## 6. Inference

Langevin dynamics는 score 방향 이동과 랜덤 노이즈를 결합한다. NCSN은 큰 노이즈 수준부터 작은 수준으로 진행한다. 연속 SDE는 Euler–Maruyama 등으로 근사한다. 복잡한 업데이트 계수보다 역할을 기억하자.

## 7. Probability flows

$$
dx=[f(x,t)-\tfrac12g(t)^2\nabla_x\log p_t(x)]dt
$$

Probability Flow ODE는 확률 항 없이 대응 SDE와 동일한 시간별 주변분포를 만드는 결정론적 흐름이다. 개별 궤적까지 같다는 뜻은 아니다.

![SDE와 PF-ODE](/diffusion/ch02-flow.svg)

## 핵심 키워드 총정리

| 개념 | 한 줄 정의 |
|---|---|
| Score | 로그 밀도 기울기 |
| DSM | 조건부 score로 학습 |
| NCSN | 노이즈 조건부 score network |
| Drift | 결정론적 이동 |
| SDE | 확률 미분방정식 |
| PF-ODE | 같은 주변분포의 결정론적 흐름 |

## 서술형 복습

::: details Q1. 왜 log를 쓰나?
정규화 상수가 미분에서 사라진다.
:::

::: details Q2. DSM은 왜 필요한가?
실제 score를 직접 알 수 없어 알려진 조건부 score를 학습 목표로 사용한다.
:::

::: details Q3. Drift와 Diffusion 차이는?
결정론적 이동과 확률적 변화이다.
:::

::: details Q4. PF-ODE와 SDE 차이는?
확률 항은 없지만 대응 SDE와 동일한 주변분포를 갖는다.
:::

## 원 논문과 실제 생성 이미지

[Score-based SDE 실제 생성 결과 및 설명](https://yang-song.net/blog/2021/score/) · [NCSN 논문](https://arxiv.org/abs/1907.05600) · [SDE 논문](https://arxiv.org/abs/2011.13456)

출처: Stanford CME 296 Lecture 2, [공식 강의 사이트](https://cme296.stanford.edu/). 자체 학습용 설명과 도식이며 우선순위는 확정된 출제 범위가 아니다.
