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

## 심화 이해 · 공간, 표현, 조건을 구분하기

### Pixel space와 Latent space

픽셀은 이미지의 RGB 값 전체를 뜻한다. 가까운 픽셀 사이에는 상당한 중복이 있다. 큰 이미지를 픽셀 단위로 반복 생성하면 계산 부담이 높다.

Semantic similarity는 전체 객체나 구조의 유사성, perceptual similarity는 시각적인 세부 질감 등을 비교하는 관점이다. 강의는 압축 표현이 구조적 의미를 잘 유지하기를 요구한다. 다만 모든 latent 방향에 인간이 해석할 수 있는 의미가 있다는 보장은 없다.

### AE와 VAE의 차이

![VAE의 입력·샘플링·복원](/diffusion/ch04-vae.svg)

| 비교 | AE | VAE |
|---|---|---|
| Encoder 출력 | 고정된 latent 표현 | 조건부 잠재 분포의 파라미터 |
| latent 생성 | 직접 표현 | 재파라미터화로 샘플링 |
| 기본 목표 | 재구성 | 재구성 + 분포 정규화 |
| Decoder | latent → pixel | latent → pixel |

VAE에서 평균과 표준편차를 예측하고 noise를 사용해 latent를 얻는 이유는 확률적인 latent 분포와 학습 가능한 샘플링 표현을 만들기 위해서다. KL 정규화가 전체 aggregated latent를 완벽한 정규분포로 만든다는 뜻은 아니다.

### 왜 VAE 복원 이미지가 흐릿할 수 있는가?

픽셀 오차만 최소화하면 여러 가능한 세부 질감의 평균에 가까운 결과가 나올 수 있다. 강의의 refined VAE에서는 다음 목적을 결합한다.

| 손실 | 비교하는 것 | 목적 |
|---|---|---|
| Pixel reconstruction | 원본과 복원 픽셀 | 기본 복원 |
| Perceptual | 사전학습 모델의 feature | 지각적 유사성 |
| Adversarial | 판별기의 신호 | 사실적인 질감 |
| KL regularization | posterior와 prior | 잠재 공간 구조 |

Encoder는 압축하면서 높은 주파수의 일부 정보를 잃을 수 있고 Decoder는 남은 표현에서 세밀한 질감을 복원한다. 복원된 모든 픽셀이 원본과 일치한다는 뜻은 아니다.

### Latent Diffusion의 학습과 추론

![Latent 기반 전체 시스템](/diffusion/ch04-ldm.svg)

VAE 자체를 먼저 학습한 뒤, 일반적인 latent diffusion 학습에서는 고정된 encoder로 얻은 latent를 사용한다. 생성 모델의 학습 목표는 CH 1~3에서 배운 noise, score, velocity 중 해당 방식에 필요한 값이다.

추론에서는 원본 이미지를 encoder에 넣지 않고 랜덤 latent를 샘플링한다. 예측 모델과 solver의 반복이 끝나면 decoder로 픽셀을 복원한다.

### CLIP은 왜 필요한가?

"책 읽는 곰인형"이라는 문장을 이미지에 직접 더할 수는 없다. 텍스트를 벡터로 바꾸고 이미지 표현과 의미 관계를 학습해야 한다.

![CLIP 구조 및 정답 쌍](/diffusion/ch04-clip.svg)

CLIP은 각각의 이미지와 텍스트를 encoder에 통과시켜 embedding을 얻고, 배치의 모든 쌍에 대한 유사도를 비교한다. 정답 대각선은 높이고 다른 쌍의 유사도는 낮추는 것이 핵심이다.

강의의 표현 학습 관점에서 text encoder, image encoder, VAE는 역할이 다르다. CLIP은 이미지를 직접 그리지 않는다. 생성 모델의 conditioning 표현 또는 이미지–텍스트 의미 유사도에 활용될 수 있다.

### Classifier Guidance에서 CFG로

Bayes 관점에서 조건부 score는 무조건 score와 분류기의 조건 확률 기울기를 합한 것으로 표현된다.

$
\nabla_x\log p_t(x|c)=\nabla_x\log p_t(x)+\nabla_x\log p_t(c|x)
$

Classifier Guidance는 noisy sample의 클래스를 예측하는 별도 classifier가 필요하다. CFG는 하나의 모델을 조건부와 무조건부 상황 모두에서 학습한다. 학습 중 일정 비율로 조건을 제거하는 방식으로 무조건 예측을 학습할 수 있다.

![CFG의 외삽](/diffusion/ch04-cfg.svg)

예시: 동일한 현재 상태에서 무조건 예측 2, 조건부 예측 3이면 guidance scale 2에서 결과는 4이다. 이 숫자는 한 성분의 산술 예시이며 실제 예측은 tensor이다.

| scale (이 문서의 표기) | 결과 |
|---|---|
| 0 | 무조건 예측 |
| 1 | 조건부 예측 |
| 1보다 큼 | 조건 차이를 외삽하여 강화 |

논문마다 scale의 기호나 기준이 다를 수 있다. 강한 guidance가 항상 품질 향상을 보장하지 않고 다양성 감소나 왜곡이 발생할 수 있다. 일반적인 CFG는 두 예측이 필요하며 batch로 병렬 처리할 수 있다.

::: details 심화 Q. VAE가 생성 모델인가, CLIP이 생성 모델인가?
이 강의의 latent diffusion 시스템에서는 VAE는 압축·복원, CLIP 등의 encoder는 조건 표현, U-Net/DiT는 생성에 필요한 값을 예측하고 sampler/solver는 상태를 갱신한다. 서로 역할이 다르다.
:::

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
