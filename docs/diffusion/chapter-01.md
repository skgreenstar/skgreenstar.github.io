---
title: CH 01 · Diffusion · DDPM
---
# CH 01 · Diffusion · DDPM

무작위 노이즈에서 어떻게 새로운 이미지를 만들까? 1장은 이미지에 노이즈를 넣는 규칙을 정의하고, 그 반대 방향을 신경망으로 학습하는 방법이다.

::: tip 학습 목표
각 섹션의 핵심 질문에 자신의 말로 답할 수 있도록 공부한다. 수식은 먼저 입출력과 역할을 이해한다.
:::

## 1. 학습 로드맵

| 섹션 | 학습 우선순위 |
|---|---|
| Motivation | ★★★ |
| Forward / Reverse process | ★★★★★ |
| Variational formulation | ★★★★★ |
| Training | ★★★★★ |
| Inference | ★★★★★ |
| Faster sampling | ★★★★★ |

## 2. Motivation

데이터 분포에서 새로운 샘플을 뽑는 것이 목표다. 원본 사진을 복사하는 것이 아니라 비슷한 분포의 새로운 이미지를 만든다.

## 3. Forward / Reverse process

Forward는 정해진 Gaussian 규칙으로 노이즈를 추가한다. Reverse는 학습된 모델로 노이즈를 제거하는 방향의 분포를 근사한다.

$$
q(x_t|x_{t-1})=\mathcal N(\sqrt{1-\beta_t}x_{t-1},\beta_t I)
$$

$$
x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon
$$

$\alpha_t=1-\beta_t$, $\bar\alpha_t=\prod_{i=1}^t\alpha_i$, $\epsilon\sim\mathcal N(0,I)$. 원하는 시점의 noisy image를 한 번에 만들 수 있다. DDPM에서는 $t=0$이 clean, $t=T$가 noise이다.

![Forward와 Reverse](/diffusion/ch01-process.svg)

## 4. Variational formulation

로그 우도를 직접 계산하기 어려워 ELBO라는 하한을 최적화한다. Gaussian 역분포 사이의 KL divergence를 정리하면 간단한 노이즈 예측 손실로 연결된다.

![Likelihood에서 noise loss까지](/diffusion/ch01-loss.svg)

$$
\mathcal L_{\rm simple}=\mathbb E\|\epsilon-\epsilon_\theta(x_t,t)\|^2
$$

ELBO 유도 전체보다는 왜 실제 노이즈와 예측 노이즈를 비교하는지 이해하자.

## 5. Training

원본 이미지, 임의의 시간, 실제 Gaussian noise를 샘플링한다. $x_t$를 만들고 신경망에 입력하여 실제 noise와 예측 noise의 MSE를 최소화한다.

![학습 아키텍처](/diffusion/ch01-train.svg)

## 6. Inference

랜덤 노이즈에서 출발해 같은 신경망을 반복 호출한다. Sampler가 예측값을 이용해 현재 상태를 갱신한다.

$$
x_{t-1}=\frac1{\sqrt{\alpha_t}}\left(x_t-\frac{1-\alpha_t}{\sqrt{1-\bar\alpha_t}}\epsilon_\theta(x_t,t)\right)+\sigma_t z
$$

마지막 단계에는 새 노이즈를 넣지 않는다. 계수 암기보다 예측과 샘플링의 역할을 구분하자.

![추론 아키텍처](/diffusion/ch01-infer.svg)

## 7. Faster sampling

DDIM은 같은 노이즈 예측 모델을 재사용하면서 더 적은 단계로 샘플링할 수 있다. 결정론적 설정에서는 중간 랜덤 노이즈 주입이 없다. 스텝을 줄이면 속도는 빨라지지만 품질은 설정에 따라 달라진다.

## 심화 이해 · DDPM을 처음부터 연결하기

### 왜 생성 모델에 노이즈를 넣는가?

일반적인 분류 모델은 이미지가 주어지면 클래스 하나를 예측한다. 생성 모델은 반대로 학습 데이터와 유사한 새로운 이미지 자체를 만들어야 한다. 이미지의 모든 픽셀에 대한 결합분포를 직접 표현하기 어렵기 때문에 DDPM은 복잡한 이미지 분포를 단순한 Gaussian 분포로 변환하는 Forward 과정과 그 역과정으로 문제를 나눈다.

![노이즈 변화 예시](/diffusion/ch01-process.svg)

위 그림은 실제 모델 출력이 아니라 노이즈 증가를 설명하기 위한 예시이다. 중요한 점은 Forward에서 사용한 노이즈를 알고 있기 때문에 학습 정답을 자동으로 만들 수 있다는 것이다.

### Forward의 세 가지 계수

| 기호 | 의미 | 값의 변화 |
|---|---|---|
| $\beta_t$ | 이번 단계에서 사용하는 noise variance | schedule에 의해 결정 |
| $\alpha_t$ | 이번 단계에서 유지하는 신호의 제곱 비율 | $1-\beta_t$ |
| $\bar\alpha_t$ | 처음부터 현재까지 누적된 신호 유지 계수 | $\prod_{i=1}^t\alpha_i$ |

예를 들어 $\bar\alpha_t=0.64$이면 원본 신호의 계수는 0.8, noise의 계수는 0.6이다. 원본 값이 2, noise가 -1이면 noisy sample은 1.0이다. 이것은 한 성분의 계산 예시이며 전체 이미지에서는 모든 성분에 적용한다.

### 왜 Reverse는 학습해야 하나?

Forward는 원본에 노이즈를 섞는 규칙이므로 직접 계산할 수 있다. Reverse에서는 현재 noisy sample만 알고 원본을 모른다. 같은 noisy 상태와 호환되는 원본이 여러 개일 수 있으므로 단순히 Forward 식을 역산한다고 해결되지 않는다. 모델은 데이터 전체의 통계적 패턴을 학습한다.

| 구분 | Forward | Reverse |
|---|---|---|
| 분포 | $q(x_t\mid x_{t-1})$ | $p_\theta(x_{t-1}\mid x_t)$ |
| 파라미터 | 고정된 schedule | 학습된 신경망 |
| 방향 | clean → noise | noise → clean |
| 역할 | 학습 정답 구성 | 새로운 이미지 생성 |

### ELBO에서 왜 MSE가 나오는가?

![손실함수 연결](/diffusion/ch01-loss.svg)

최대화하고 싶은 것은 데이터 로그 우도이다. 그런데 모든 중간 상태를 적분하기 어렵다. ELBO를 도입하고 항을 정리하면 실제 posterior와 모델의 reverse transition 사이 KL divergence가 등장한다. Gaussian 평균의 차이를 노이즈 예측 오차로 표현하면 단순화된 DDPM loss가 된다. 실제 원 논문에서는 가중된 variational loss와 simplified loss가 구별된다.

**시험 대비:** 복잡한 계수 유도보다는 likelihood → ELBO → KL → noise MSE의 연결을 말로 설명할 수 있어야 한다.

### 학습과 추론을 구분하자

| 단계 | Training | Inference |
|---|---|---|
| 원본 이미지 | 있음 | 없음 |
| 실제 노이즈 정답 | 있음 | 없음 |
| 모델 입력 | 임의 시점의 noisy sample, t | 현재 sample, t |
| 모델 출력 | 예측 노이즈 | 예측 노이즈 |
| 다음 행동 | loss 계산, backpropagation | sampler로 상태 업데이트 |

학습 때는 모든 타임스텝을 순서대로 거칠 필요가 없다. 누적 계수로 임의의 $x_t$를 만들어 바로 학습할 수 있다. 반면 추론에서는 모델이 예측한 결과를 바탕으로 다음 상태를 반복 계산한다.

### DDIM과 속도·품질

DDIM은 같은 학습된 noise predictor를 이용할 수 있는 대안적인 생성 과정이다. 결정론적 설정에서는 고정된 초기 noise에서 매번 같은 결과가 생성된다. 단계를 줄이는 것은 신경망 호출 횟수를 줄이는 일이므로 빨라질 수 있다. 다만 너무 큰 간격을 사용하면 근사 오차가 커질 수 있다.

::: details 심화 Q. Forward에서 사용한 noise를 알고 있는데 왜 생성에는 신경망이 필요한가?
학습할 때는 원본과 noise를 모두 알고 있지만 생성할 때는 초기 noise만 알고 원본이 존재하지 않기 때문이다. 학습한 predictor로 가능한 데이터 분포 방향의 정보를 추정해야 한다.
:::

## 핵심 키워드 총정리

| 개념 | 한 줄 정의 |
|---|---|
| Forward | 이미지 → 노이즈 |
| Reverse | 노이즈 → 이미지 |
| ELBO | 로그 우도의 하한 |
| KL | 두 분포 간 차이 |
| DDIM | 대안적 샘플링 방식 |

## 서술형 복습

::: details Q1. 왜 Forward를 정의하나?
학습용 noisy image와 노이즈 정답을 직접 만들기 위해서다.
:::

::: details Q2. ELBO를 쓰는 이유는?
로그 우도를 직접 계산하기 어려워 계산 가능한 하한을 최적화한다.
:::

::: details Q3. 학습과 추론 차이는?
학습은 노이즈 예측기를 학습하고 추론은 랜덤 노이즈에서 반복 갱신한다.
:::

::: details Q4. DDIM의 목적은?
적은 샘플링 단계로 빠르게 생성하는 것이다.
:::

## 원 논문과 실제 생성 이미지

[DDPM 논문 및 실제 생성 이미지](https://hojonathanho.github.io/diffusion/) · [DDIM 논문](https://arxiv.org/abs/2010.02502)

출처: Stanford CME 296 Lecture 1, [공식 강의 사이트](https://cme296.stanford.edu/). 자체 학습용 설명과 도식이며 우선순위는 확정된 출제 범위가 아니다.
