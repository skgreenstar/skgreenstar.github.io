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
