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

## 심화 이해 · Score Matching에서 SDE까지

### Score는 확률 그 자체가 아니다

Score는 특정 위치의 확률밀도가 얼마나 높은지를 나타내는 스칼라가 아니라, 그 위치에서 로그밀도를 증가시키는 방향과 크기를 나타내는 벡터이다. 산의 높이가 확률밀도라면 score는 현재 위치의 경사이다.

$p(x)=f(x)/Z$이면 $\nabla_x\log p(x)=\nabla_x\log f(x)$이다. $Z$는 $x$에 대한 상수이기 때문에 사라진다. 이것이 정규화하기 어려운 분포에서 score를 배우는 중요한 동기이다.

### 왜 DSM과 NCSN이 등장하는가?

| 접근법 | 핵심 아이디어 | 어려움 또는 특징 |
|---|---|---|
| Explicit Score Matching | 실제 score와 모델 score의 차이 최소화 | 실제 데이터 score를 모름 |
| Implicit Score Matching | 부분적분으로 실제 score 항 제거 | 고차원에서 미분 계산 부담 |
| Sliced Score Matching | 무작위 방향에 투영해 계산 | 투영 기반 추정 |
| Denoising Score Matching | 알고 있는 perturbation의 조건부 score 이용 | 직접 계산 가능한 학습 목표 |

Gaussian noise를 추가하면 $\tilde x=x+\sigma\epsilon$이다. 조건부 score는 $(x-\tilde x)/\sigma^2=-\epsilon/\sigma$이다. 즉 원본 방향으로 향하는 벡터를 학습 정답으로 만들 수 있다. 조건부 score와 주변 score는 샘플마다 동일하지 않지만, 평균적인 MSE 최적해가 주변 score를 근사한다.

NCSN은 작은 noise에서만 학습하는 대신 여러 $\sigma$에서 score를 학습한다. 큰 noise는 낮은 밀도 영역에서도 연결된 정보를 제공하고 작은 noise는 세밀한 구조를 표현한다.

### DDPM과 Score Matching의 연결

$
x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon
$

$
\nabla_{x_t}\log q(x_t|x_0)=-\frac{\epsilon}{\sqrt{1-\bar\alpha_t}}
$

같은 Gaussian perturbation에서는 noise와 조건부 score가 부호 및 스케일 변환으로 연결된다. 따라서 서로 완전히 별개의 이미지 생성 원리라기보다 관련된 예측 방식으로 이해해야 한다.

### 연속시간 표현이 필요한 이유

DDPM의 이산 단계를 아주 작은 시간 간격으로 생각하면 변화량을 미분방정식으로 표현할 수 있다.

![SDE 변화의 두 성분](/diffusion/ch02-sde.svg)

| 구성 | 직관 |
|---|---|
| $f(x,t)dt$ | 시간에 따른 규칙적인 이동 |
| $g(t)dW$ | Brownian motion에서 오는 무작위 변화 |
| VP SDE | 분산이 제한된 형태의 perturbation |
| VE SDE | 분산이 증가하는 형태의 perturbation |

Reverse SDE에는 score가 등장한다. 이는 시간 역방향으로 분포를 되돌리는 데 필요한 보정 방향이다. 단순히 Forward noise의 부호를 바꾸는 것이 아니다.

### Langevin dynamics와 수치 해법

Langevin 업데이트는 score에 따른 이동과 랜덤 변화로 이루어진다. NCSN에서는 높은 noise부터 낮은 noise 수준으로 진행한다. SDE의 연속 경로를 컴퓨터에서 계산할 때는 Euler–Maruyama 등의 이산 근사를 사용한다. 핵심은 모델이 score를 추정하고 수치 해법이 상태를 갱신한다는 역할 분리이다.

### Probability Flow ODE는 왜 중요한가?

![확률적 경로와 결정론적 경로](/diffusion/ch02-flow.svg)

SDE에서 랜덤 항을 단순히 삭제하면 일반적으로 같은 분포가 유지되지 않는다. PF-ODE는 score 보정 계수를 조정하여 대응 SDE와 시간별 주변분포를 공유하도록 구성한다. 이론적 동일성은 정확한 score와 연속 적분을 전제로 한다. 실제 유한 스텝 계산에는 근사 오차가 생긴다.

::: details 심화 Q. PF-ODE가 SDE와 같은 분포를 갖는다면 같은 이미지를 생성하는가?
개별 샘플 경로가 같다는 뜻은 아니다. 시간별 전체 샘플의 주변분포가 같다는 뜻이다.
:::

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
