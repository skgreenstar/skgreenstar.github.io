---
title: CH 04 · Latent Space · Multimodal Guidance
---
# CH 04 · Latent Space · Multimodal Guidance

앞의 장에서는 어떻게 생성할지 배웠다. 4장은 어디에서 생성하고, 사용자 요청에 맞는 이미지를 어떻게 만들지 배운다. VAE, CLIP, CFG의 역할을 구분하는 것이 핵심이다.

::: tip 학습 목표
각 섹션의 핵심 질문에 자신의 말로 답할 수 있도록 공부한다. 수식은 먼저 입출력과 역할을 이해한다.
:::

## 1. 학습 로드맵

| 섹션 | 학습 우선순위 |
|---|---|
| From pixel to latent space | ★★★ |
| Latent diffusion models | ★★★★★ |
| Text representation | ★★★★★ |
| Image representation | ★★★★★ |
| Contrastive learning | ★★★★★ |
| Guidance | ★★★★★ |

## 2. From pixel to latent space

픽셀 공간은 차원이 높고 중복 정보가 많다. Autoencoder는 이미지의 압축 표현을 만들고 복원하는 proxy task를 학습한다.

![Autoencoder와 VAE](/diffusion/ch04-vae.svg)

VAE는 인코더가 평균과 분산을 예측하고, latent를 샘플링하도록 구성한다.

$$
z=\mu+\sigma\odot\epsilon,\qquad \epsilon\sim\mathcal N(0,I)
$$

$$
\mathcal L=\mathcal L_{\rm recon}+\lambda D_{\rm KL}(q_\phi(z|x)\|p(z))
$$

재구성 손실은 원본 복원, KL 정규화는 latent 분포의 구조를 유도한다. 실제 이미지 VAE에는 지각 손실 등도 사용될 수 있다.

## 3. Latent diffusion models

학습 시 VAE encoder로 이미지를 압축하고, latent에서 생성 모델을 학습한다. 추론 시 랜덤 latent에서 출발해 생성 모델을 반복 호출하고, 마지막에 VAE decoder로 픽셀 이미지를 복원한다.

![Latent diffusion 실제 시스템 구조의 개념도](/diffusion/ch04-ldm.svg)

예를 들어 512×512×3 이미지를 64×64×4 latent로 표현하면 원소 수가 48분의 1로 줄어든다. 이는 예시이며 실제 압축률은 VAE마다 다르다.

## 4. Text representation

텍스트를 토큰화하고 Text Encoder로 문맥을 담은 벡터를 만든다. 생성 모델은 이 벡터를 조건으로 사용한다. 텍스트 인코더는 그림을 그리는 모델이 아니라 무엇을 그릴지 표현하는 모듈이다.

## 5. Image representation

이미지 인코더는 이미지를 의미나 시각 특징을 담은 벡터로 표현한다. VAE latent는 이미지 복원에 필요한 공간 정보를 보존하는 목적이고 CLIP 이미지 embedding은 텍스트와 의미를 정렬하는 목적이다. 두 표현은 다르다.

## 6. Contrastive learning

CLIP은 짝이 맞는 이미지와 텍스트 임베딩의 유사도를 높이고 다른 쌍의 유사도를 낮춘다.

![CLIP 학습 아키텍처](/diffusion/ch04-clip.svg)

유사도 행렬의 대각선이 정답 쌍이다. 이미지와 텍스트에 각각 인코더를 적용하고 대조 학습을 통해 공통 의미 공간에 정렬한다.

## 7. Guidance

조건 없는 생성은 랜덤한 데이터 분포의 샘플을 만든다. 조건부 생성은 프롬프트 등 조건을 추가한다.

Classifier guidance는 별도 분류기의 기울기를 이용한다. Classifier-free guidance(CFG)는 별도 분류기 없이 조건 있는 예측과 없는 예측의 차이를 증폭한다.

$$
\epsilon_{\rm CFG}=\epsilon_\theta(x_t,t,\varnothing)+w[\epsilon_\theta(x_t,t,c)-\epsilon_\theta(x_t,t,\varnothing)]
$$

![CFG 조건 강화](/diffusion/ch04-cfg.svg)

이 표기에서는 w=0이면 무조건 예측, w=1이면 조건부 예측이다. 강한 guidance는 프롬프트 반영을 높일 수 있지만 과도하면 품질과 다양성이 저하될 수 있다.

## 핵심 키워드 총정리

| 개념 | 한 줄 정의 |
|---|---|
| Pixel space | 원본 픽셀 배열 |
| Latent space | 압축된 이미지 표현 |
| VAE | 분포에 구조를 유도하는 확률적 Autoencoder |
| CLIP | 텍스트와 이미지 의미 정렬 |
| Contrastive learning | 올바른 쌍의 유사도를 높이는 학습 |
| CFG | 조건부·무조건 예측의 차이를 강화 |

## 서술형 복습

::: details Q1. 왜 latent에서 생성하나?
픽셀 공간의 높은 차원과 중복을 줄여 계산 부담을 낮추기 위해서다.
:::

::: details Q2. VAE의 두 손실 역할은?
재구성과 latent 분포 정규화이다.
:::

::: details Q3. VAE와 CLIP의 차이는?
VAE는 이미지 압축·복원, CLIP은 이미지와 텍스트 의미 정렬을 담당한다.
:::

::: details Q4. CFG는 어떻게 조건을 반영하나?
조건부 예측과 무조건 예측의 차이를 가중하여 강조한다.
:::

## 원 논문과 실제 생성 이미지

[Latent Diffusion 원 논문 및 이미지 갤러리](https://ommer-lab.com/research/latent-diffusion-models/) · [CLIP 공식 연구 설명](https://openai.com/index/clip/) · [CFG 논문](https://arxiv.org/abs/2207.12598)

출처: Stanford CME 296 Lecture 4, [공식 강의 사이트](https://cme296.stanford.edu/). 자체 학습용 설명과 도식이며 우선순위는 확정된 출제 범위가 아니다.
