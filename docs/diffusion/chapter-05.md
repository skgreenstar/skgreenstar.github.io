---
title: CH 5 · Image Generation Architectures
---
# CH 5 · 이미지 생성 아키텍처

::: tip 핵심
1~3장은 무엇을 예측할지, 4장은 어디에서 무엇을 생성할지, 5장은 그 예측을 어떤 신경망으로 구현할지 배운다.
:::

![챕터 연결 및 생성 과정](/diffusion/architecture.svg)

| 장 | 핵심 개념 | 예측값 / 역할 |
| --- | --- | --- |
| 1 | DDPM | Noise |
| 2 | Score Matching | Score |
| 3 | Flow Matching | Velocity |
| 4 | VAE, Embedding, CFG | 표현과 조건 |
| 5 | U-Net, DiT, MM-DiT | 예측 신경망 |

## 1. Motivation

강의 p. 4–12. 모델은 noisy latent $x_t$, timestep $t$, condition $c$를 받아 속도 $u_\theta(x_t,t,c)$ 등을 예측한다. 목표는 전체 구조 파악, 지역적 디테일 보존, 외부 조건 반영, 계산 확장성이다.

예를 들어 책을 읽는 곰인형의 전체 자세, 털의 질감, 책과 손의 관계, 프롬프트를 모두 반영해야 한다.

## 2. U-Net

CNN 기반의 U자형 신경망. 축소 경로에서 넓은 문맥을 파악하고 확대 경로에서 공간 해상도를 복원한다. Skip Connection은 같은 해상도의 앞단 특징을 전달해 디테일을 보완한다.

![U-Net과 DiT 비교](/diffusion/backbones.svg)

| 개념 | 한 줄 정의 |
| --- | --- |
| Convolution | 필터로 주변의 특징을 추출 |
| Stride | 필터 이동 간격 |
| Receptive field | 특정 특징이 참조할 수 있는 입력 영역 |
| Inductive bias | 지역성 등 구조 자체에 내재된 사전 가정 |
| Downsampling | 해상도 축소로 넓은 문맥 처리 |
| Upsampling | 해상도 확대 |
| Skip connection | 앞단의 공간 특징을 뒤쪽으로 전달 |
| Condition injection | 시간이나 조건을 특징에 추가하거나 scale/shift로 조절 |

## 3. Diffusion Transformer (DiT)

이미지 또는 latent를 패치로 나누고 벡터로 변환한 뒤 위치 정보를 추가한다. Transformer 블록은 이미지 토큰 사이의 관계를 처리하며 출력은 다시 공간 배열로 변환된다.

| 개념 | 한 줄 정의 |
| --- | --- |
| Patchify | 공간 배열을 작은 조각으로 분할 |
| Patch embedding | 조각을 벡터 토큰으로 투영 |
| Positional embedding | 위치 정보 전달 |
| Self-attention | 이미지 토큰 사이의 관계 계산 |
| Cross-attention | 이미지 토큰이 조건 토큰을 참조 |
| In-context conditioning | 조건을 토큰 시퀀스에 함께 입력 |
| adaLN | 조건에 따라 정규화된 특징을 scale/shift |
| adaLN-Zero | 잔차 분기의 게이트를 초기에는 0으로 시작하는 조건 주입 방식 |

$$
\operatorname{adaLN}(h,k)=\gamma(k)\odot\operatorname{LN}(h)+\beta(k)
$$

여기서 $k$는 시간과 조건의 표현이다. 수식 암기보다 조건에 따라 모델 내부 동작을 조절한다는 의미가 중요하다.

| 비교 | U-Net | DiT |
| --- | --- | --- |
| 중심 연산 | Convolution | Attention |
| 처리 단위 | Feature map | Patch token |
| 전체 구조 | 계층적 축소 | 토큰 간 관계 |
| 조건 | 특징 조절, cross-attention | adaLN, cross-attention 등 |
| 예시 | SD 1.5, SDXL | DiT, SD3, FLUX 계열 |

생성 알고리즘(DDPM, Flow Matching)과 신경망 구조(U-Net, DiT)는 별개의 선택이다.

## 4. End-to-end example

![전체 추론 과정](/diffusion/architecture.svg)

1. 텍스트 인코더가 프롬프트를 조건 벡터로 변환한다.
2. 초기 latent를 랜덤 노이즈에서 샘플링한다.
3. U-Net 또는 DiT에 latent, 시간, 조건을 입력한다.
4. 예측값으로 sampler/solver가 latent를 갱신한다.
5. 반복 후 VAE decoder가 최종 latent를 픽셀 이미지로 복원한다.

Flow Matching의 Euler 갱신 예시:

$$
x_{t+\Delta t}=x_t+u_\theta(x_t,t,c)\Delta t
$$

VAE encoder는 학습 이미지의 압축 표현을 얻는 데 사용된다. 텍스트만으로 생성할 때 초기 노이즈를 얻기 위해 VAE encoder가 필요한 것은 아니다.

## 5. Multimodal DiT

![Cross Attention과 Joint Attention](/diffusion/attention.svg)

Cross-attention은 이미지 Q가 텍스트 K,V를 참조하는 방식이다. Joint attention은 이미지와 텍스트 토큰이 함께 attention에 참여한다. 빨간 모자와 파란 책처럼 객체와 속성의 관계를 학습하는 데 활용된다.

| 구조 | 설명 |
| --- | --- |
| Single-stream | 두 모달리티를 공통 스트림에서 처리 |
| Double-stream | 별도 가중치의 경로에서 처리하면서 joint attention으로 교류 |
| Hybrid | 두 유형의 블록을 결합 |

## 6. Optimizations

일반 full attention의 점수 개수는 토큰 수의 제곱이다. VAE 공간 축소율 8, patch 크기 2를 가정한 학습용 예시:

| 이미지 해상도 | 토큰 수 | Attention 점수 수 |
| --- | ---: | ---: |
| 256 × 256 | 256 | 65,536 |
| 512 × 512 | 1,024 | 1,048,576 |
| 1024 × 1024 | 4,096 | 16,777,216 |

해상도를 두 배로 하면 토큰은 네 배, 점수 개수는 열여섯 배가 된다. 실제 전체 FLOPs나 실행 시간은 아니다. latent 표현, patch 크기, 효율적 attention 구현 등의 필요성을 이해한다.

## 7. 서술형 복습

::: details Q1. DDPM과 U-Net의 차이는?
DDPM은 생성 및 학습 방식이며 U-Net은 필요한 노이즈 등을 예측하는 신경망 구조이다.
:::
::: details Q2. U-Net에서 skip connection은 왜 필요한가?
축소 과정에서 손실될 수 있는 세부 공간 정보를 확대 경로에 전달한다.
:::
::: details Q3. DiT는 이미지를 어떻게 입력하는가?
패치로 분할하고 embedding과 위치 정보를 추가하여 Transformer에 입력한다.
:::
::: details Q4. adaLN은 왜 사용하는가?
시간 및 조건에 따라 정규화된 내부 특징을 scale/shift한다.
:::
::: details Q5. Cross-attention과 Joint attention의 차이는?
전자는 한 모달리티가 다른 모달리티를 참조하고 후자는 두 모달리티의 토큰을 함께 attention에 참여시킨다.
:::
::: details Q6. DiT와 Flow Matching의 차이는?
DiT는 신경망 구조이고 Flow Matching은 분포를 이동시키는 속도장을 학습하는 생성 방식이다.
:::
::: details Q7. VAE와 DiT의 역할 차이는?
VAE는 이미지와 latent 사이의 표현 변환, DiT는 생성 과정에서 필요한 값의 예측을 담당한다.
:::

## 출처 및 학습 범위

Stanford CME 296 Lecture 5 (171 slides), [공식 강의 사이트](https://cme296.stanford.edu/). Motivation, U-Net, Diffusion Transformer, End-to-end example, Multimodal DiT, Optimizations 순서로 재구성했다. 도식과 연습 문제, 중요 개념 선정은 자체 학습 보조 자료이며 실제 시험 출제를 보장하지 않는다.
