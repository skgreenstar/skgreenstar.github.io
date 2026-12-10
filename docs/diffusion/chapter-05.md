---
title: CH 5 · Image Generation Architectures
---
# CH 5 · 이미지 생성 아키텍처

5장은 처음부터 세부적인 아키텍처나 수식을 이해하려고 하면 상당히 어려울 수 있어요. 그런데 앞에서 배운 1~4장과 연결해서 보면, 사실 5장에서 배우려는 목적은 상당히 명확합니다.

**1~4장이 이미지를 생성하는 방법에 관한 이론이었다면, 5장은 그 이론을 실제로 구현하는 신경망의 구조를 배우는 장입니다.**

즉, 이번 장의 핵심은 **U-Net과 Diffusion Transformer(DiT)** 입니다.

## 1. 먼저 1~5장의 연결 관계를 이해하자

| 챕터 | 핵심 주제 | 우리가 해결하려는 문제 |
|---|---|---|
| CH 1 | DDPM | 어떤 노이즈를 제거해야 하는가? |
| CH 2 | Score Matching | 어느 방향으로 이동해야 데이터의 확률 밀도가 높아지는가? |
| CH 3 | Flow Matching | 어느 방향으로 얼마나 이동해야 하는가? |
| CH 4 | Latent Space, Guidance | 어디에서 생성하고, 어떻게 원하는 이미지를 생성하는가? |
| **CH 5** | **Model Architecture** | **이 모든 것을 어떤 신경망으로 구현하는가?** |

![1~5장 연결 관계](/diffusion/roadmap.svg)

앞에서 배웠던 다음 세 가지 함수 기억나시죠?

| 생성 방식 | 신경망이 예측하는 값 |
|---|---|
| DDPM | $\epsilon_\theta(x_t,t)$ : Noise |
| Score Matching | $s_\theta(x_t,t)$ : Score |
| Flow Matching | $u_\theta(x_t,t)$ : Velocity |

그동안 우리는 이 함수 내부가 어떻게 생겼는지는 크게 신경 쓰지 않았습니다.

**5장은 바로 이 함수의 내부를 열어보는 과정입니다.** 강의자료 4~11페이지에서도 이를 이번 장의 학습 목표로 제시하고 있습니다.

## 2. 5장 목차별로 무엇을 배워야 할까?

171페이지를 전부 같은 깊이로 공부할 필요는 없습니다. 먼저 각 섹션이 해결하려는 문제부터 이해하세요.

| 섹션 | 핵심 학습 목표 | 중요도 |
|---|---|---|
| Motivation | 이미지 생성 신경망의 요구사항 | ★★★ |
| U-Net | 전체 구조와 세부 정보를 동시에 처리하는 방법 | ★★★★★ |
| Diffusion Transformer | 이미지를 토큰화하여 Attention으로 처리하는 방법 | ★★★★★ |
| End-to-end example | 이미지 생성 모델의 전체 동작 과정 | ★★★★★ |
| Multimodal DiT | 이미지와 텍스트를 함께 처리하는 방법 | ★★★★★ |
| Optimizations | 연산량과 메모리 사용량을 줄이는 방법 | ★★★ |

### ① Motivation — 어떤 신경망이 필요한가?

![이미지 생성 신경망의 요구사항](/diffusion/motivation.svg)

곰인형이 책을 읽는 이미지를 생성한다고 생각해 보세요. 모델은 단순히 픽셀의 색깔만 알아서는 안 됩니다.

| 요구사항 | 의미 |
|---|---|
| **Global structure** | 곰인형의 전체 형태, 책의 위치, 신체 비율 |
| **Local details** | 곰인형의 털, 눈, 코, 책의 질감 |
| **Conditioning** | 사용자 프롬프트와 현재 노이즈 단계 반영 |
| **Scalability** | 고해상도 이미지와 대규모 모델 처리 |

이 네 가지가 강의자료 12페이지에서 제시하는 아키텍처의 요구사항입니다.

**한 줄 정의:** 이미지 생성에 적합한 신경망의 조건을 이해하는 섹션입니다.

### ② U-Net — CNN 기반 이미지 생성 신경망

U-Net은 이름 그대로 U자 모양의 신경망입니다.

![U-Net 구조](/diffusion/unet.svg)

#### 실제 U-Net 아키텍처

![Ronneberger et al. 2015 U-Net architecture](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/u-net-architecture.png)

출처: [U-Net 공식 연구 페이지](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/), Ronneberger et al. (2015). 원래 모델의 출력은 segmentation map이며, diffusion에서는 예측 목적에 맞게 수정한다. 파란색 feature map, 회색 skip connection, 빨간색 downsampling, 초록색 upsampling에 주목하자.

작동 원리는 간단합니다.

| 구성 요소 | 역할 | 쉽게 이해하면 |
|---|---|---|
| Convolution | 주변 특징 추출 | 눈, 코, 털 찾기 |
| Downsampling | 공간 해상도 축소 | 멀리서 전체 보기 |
| Bottleneck | 압축된 특징 처리 | 전체적인 구조 파악 |
| Upsampling | 공간 해상도 확대 | 다시 자세히 보기 |
| Skip Connection | 앞 단계의 특징 전달 | 잃어버린 세부 정보 보완 |

#### 왜 Skip Connection이 필요한가?

이미지를 작게 축소하면 전체적인 구조를 파악하기 쉬워지지만, 세부 정보가 손실됩니다.

따라서 Encoder에서 추출한 세부 정보를 Decoder로 직접 전달합니다. 이것이 Skip Connection입니다.

#### 추가로 알아야 하는 개념

- **Receptive Field:** 신경망의 특정 위치가 볼 수 있는 입력 영역의 크기
- **Inductive Bias:** 가까운 픽셀끼리 관련성이 높다는 가정을 모델 구조에 반영하는 것
- **Condition Injection:** 시간 정보와 텍스트 조건을 신경망 내부에 전달하는 것

**한 줄 정의:** U-Net은 이미지의 전체 구조와 지역적 세부 정보를 함께 활용하여 노이즈, 스코어 또는 속도를 예측하는 CNN 기반 신경망입니다.

### ③ Diffusion Transformer (DiT) — Transformer 기반 이미지 생성 신경망

여기부터는 트랜스포머 수업과 연결해서 이해하면 훨씬 쉽습니다.

기존 U-Net은 CNN을 중심으로 이미지를 처리했지만, DiT는 이미지를 여러 개의 토큰으로 만들어 Transformer로 처리합니다.

![DiT의 토큰화와 Attention](/diffusion/dit.svg)

#### 실제 DiT 아키텍처와 생성 결과

[DiT 연구 프로젝트 — 원본 아키텍처와 이미지 갤러리](https://www.wpeebles.com/DiT) · [논문 Figure 3](https://arxiv.org/abs/2212.09748) · [공식 구현](https://github.com/facebookresearch/DiT)

원 논문 그림에서는 latent patch 입력, 반복 DiT 블록, 출력 reshape와 조건 주입 방식의 비교를 확인할 수 있다.

#### DiT에서 반드시 알아야 하는 5가지

| 키워드 | 의미 |
|---|---|
| Patchify | 이미지를 작은 조각으로 나누기 |
| Patch Embedding | 이미지 조각을 벡터 토큰으로 변환 |
| Positional Embedding | 이미지 조각의 위치 정보 전달 |
| Self-Attention | 이미지 조각들 사이의 관계 파악 |
| adaLN | 시간과 조건에 따라 내부 특징을 조절 |

#### Attention이 왜 필요한가?

곰인형의 왼쪽 눈을 생성할 때 오른쪽 눈의 위치도 고려해야 합니다. 책을 생성할 때는 곰인형의 손 위치도 고려해야 하고요.

Self-Attention을 사용하면 멀리 떨어진 이미지 조각 사이의 관계도 직접 계산할 수 있습니다.

#### adaLN(Adaptive Layer Normalization)은 무엇인가?

현재 이미지가 노이즈에 가까운 상태인지, 거의 완성된 상태인지에 따라 모델이 처리하는 방식도 달라져야 합니다.

adaLN은 시간 $t$와 조건 $c$에 따라 신경망 내부의 특징을 Scaling, Shifting하는 방식입니다.

$$
\operatorname{adaLN}(h,k)=\gamma(k)\odot\operatorname{LN}(h)+\beta(k)
$$

여기서 $k$는 시간과 조건을 결합한 표현입니다. 수식 자체보다는 **외부 조건에 따라 신경망의 내부 동작을 조절한다**는 의미가 중요합니다.

**한 줄 정의:** DiT는 이미지 특징을 토큰으로 변환하고 Transformer의 Attention을 이용하여 생성에 필요한 값을 예측하는 신경망입니다.

#### U-Net vs. DiT

![U-Net과 DiT 비교](/diffusion/backbones.svg)

| 구분 | U-Net | DiT |
|---|---|---|
| 기반 기술 | CNN | Transformer |
| 처리 단위 | Feature Map | Patch Token |
| 핵심 연산 | Convolution | Self-Attention |
| 전체 구조 파악 | 계층적 축소 | 토큰 간 Attention |
| 조건 주입 | Feature modulation, Cross-Attention 등 | adaLN, Cross-Attention 등 |
| 대표 모델 | DDPM, SD 1.5, SDXL | DiT, SD3, FLUX 계열 |

중요한 것은 **U-Net에서 DiT로 변경한다고 해서 DDPM이나 Flow Matching의 생성 원리까지 반드시 변경되는 것은 아니라는 점**입니다. 생성 알고리즘과 신경망 아키텍처는 서로 다른 개념입니다.

### ④ End-to-end example — 전체 이미지 생성 과정

개인적으로는 이 섹션을 가장 먼저 이해하고 나머지 세부 구조를 공부하는 것을 추천합니다. 앞에서 배웠던 1~5장의 내용이 모두 연결되기 때문입니다.

![전체 이미지 생성 과정](/diffusion/architecture.svg)

여기서 각 모듈의 역할을 혼동하지 않는 것이 중요합니다.

| 모듈 | 담당 역할 |
|---|---|
| Text Encoder | 사용자 요청을 벡터로 표현 |
| VAE Encoder | 학습 시 이미지를 Latent로 압축 |
| U-Net / DiT | 노이즈, 스코어 또는 속도 예측 |
| Sampler / Solver | 예측값을 이용해 현재 Latent 갱신 |
| VAE Decoder | 최종 Latent를 이미지로 복원 |

예를 들어 Flow Matching이라면 DiT가 속도를 예측하고, Solver가 다음 상태를 계산합니다.

$$
x_{t+\Delta t}=x_t+\underbrace{u_\theta(x_t,t,c)}_{\text{DiT prediction}}\Delta t
$$

**5장에서 배우는 것은 바로 이 수식의 $u_\theta$를 구현하는 방법입니다.**

### ⑤ Multimodal DiT — 텍스트와 이미지를 함께 이해하기

기존 이미지 생성 모델에서는 이미지 특징을 처리하면서 텍스트 정보를 참조하는 Cross-Attention 방식이 많이 사용되었습니다.

Multimodal DiT에서는 이미지와 텍스트 사이에 Joint Attention을 적용하여 두 종류의 정보를 함께 처리할 수 있습니다.

![Cross-Attention vs. Joint Attention](/diffusion/attention.svg)

#### 실제 MM-DiT 블록

![Stable Diffusion 3 MM-DiT architecture](https://images.squarespace-cdn.com/content/v1/6213c340453c3f502425776e/2b5df5af-5b84-40d5-8fc0-c8618c22488c/simplemmdit2.png)

출처: [Stability AI — Stable Diffusion 3 Research Paper](https://stability.ai/news-updates/stable-diffusion-3-research-paper). 텍스트와 이미지 각각의 modulation, linear, MLP 경로가 분리되지만 Q/K/V는 Joint Attention에서 함께 처리된다.

#### 실제 이미지 생성 결과

![Stable Diffusion 3 generated wizard and frog](https://images.squarespace-cdn.com/content/v1/6213c340453c3f502425776e/96d35c17-a76d-4f0d-a4ba-454955dbd87f/Blog%2BSD3%2B-%2BWizard%2Band%2BFrog.png)

출처: 위 Stability AI 공식 연구 페이지. 텍스트 조건, 객체, 스타일 및 이미지 안의 글자가 어떻게 반영되는지 확인하자. 외부 원본 이미지를 참조하므로 출처 사이트에서 제공을 중단할 경우 링크로 확인한다.

예를 들어 사용자가 **"빨간 모자를 쓴 곰인형이 파란 책을 읽고 있다"**라고 요청했다고 생각해 보세요.

모델은 빨간색이 모자와 연결되고, 파란색이 책과 연결된다는 관계를 파악해야 합니다. Joint Attention은 이러한 이미지와 텍스트 사이의 관계를 학습하는 데 활용됩니다.

#### 강의에서 구분하는 세 가지 구조

![Single-stream, Double-stream, Hybrid](/diffusion/streams.svg)

| 구조 | 핵심 특징 |
|---|---|
| Single-stream | 이미지와 텍스트를 동일한 스트림에서 처리 |
| Double-stream | 이미지와 텍스트에 별도 처리 경로를 두고 Joint Attention으로 상호작용 |
| Hybrid | Single-stream과 Double-stream을 결합 |

**한 줄 정의:** MM-DiT는 이미지와 텍스트 등 서로 다른 모달리티의 관계를 Joint Attention으로 학습하는 Diffusion Transformer 구조입니다.

### ⑥ Optimizations — 어떻게 더 효율적으로 생성하는가?

Transformer는 토큰 수가 많아지면 Attention의 연산 비용이 커집니다. 특히 이미지의 해상도가 높아질수록 처리해야 할 토큰이 많아집니다.

<AttentionLab />

해상도를 512에서 1024로 올리면 이미지 토큰 수는 4배, Full Attention의 점수 개수는 16배가 됩니다.

따라서 Latent Space, Patch Size, 효율적인 Attention 연산 등이 중요해집니다.

**한 줄 정의:** 이미지 생성 품질을 유지하면서 연산량, 메모리, 생성 비용을 효율적으로 관리하는 방법입니다.

## 3. 5장 핵심 키워드 총정리

기말고사를 준비한다면 우선 다음 개념들을 자기 말로 설명할 수 있어야 합니다.

| 핵심 키워드 | 반드시 기억할 내용 |
|---|---|
| CNN | 지역적 특징 추출 |
| Receptive Field | 신경망이 볼 수 있는 영역 |
| Inductive Bias | 모델에 내재된 사전 가정 |
| U-Net | 전체 구조와 세부 정보 처리 |
| Skip Connection | 세부 정보 손실 보완 |
| DiT | Transformer 기반 생성 신경망 |
| Patchify | 이미지를 토큰 단위로 분할 |
| Self-Attention | 이미지 토큰 간 관계 학습 |
| Cross-Attention | 다른 모달리티 정보 참조 |
| adaLN | 조건에 따른 내부 특징 조절 |
| Joint Attention | 이미지와 텍스트의 상호 관계 학습 |
| MM-DiT | 멀티모달 Diffusion Transformer |
| Scalability | 모델 및 데이터 규모 확장 |

## 4. 시험 대비 이해도 체크

아래 질문에 스스로 답할 수 있다면 5장의 큰 흐름을 이해한 것입니다. 질문을 눌러 답안을 확인해 보세요.

<ReviewQuiz />

## 5. 결국 5장에서 기억해야 하는 것

![전체 학습 관계](/diffusion/roadmap.svg)

트랜스포머 수업도 같이 듣고 있다면, 두 과목을 별개로 생각하지 않았으면 좋겠어요. LLM에서 텍스트 토큰을 처리하기 위해 배웠던 Transformer가 이미지 생성에서는 이미지 토큰을 처리하는 DiT로 활용되는 것입니다.

다만 LLM은 일반적으로 다음 토큰을 예측하고, DiT는 생성 과정에 필요한 노이즈나 속도 등을 예측한다는 차이가 있습니다.

**5장의 공부 순서는 U-Net → DiT → Attention과 조건 주입 → MM-DiT → 전체 생성 과정으로 추천합니다.**

위 중요도와 서술형 문제는 강의자료를 바탕으로 학습 우선순위를 판단한 것이며, 교수님이 직접 확정한 출제 중요도는 아닙니다. 복잡한 수식 유도와 세부 구현보다 전체 원리와 개념 간 관계를 이해하는 데 집중했습니다.

출처: Stanford CME 296, Lecture 5 (171 slides), Afshine & Shervine Amidi. [공식 강의 사이트](https://cme296.stanford.edu/). 도식은 자체 재구성했습니다.

<script setup>
import AttentionLab from './components/AttentionLab.vue'
import ReviewQuiz from './components/ReviewQuiz.vue'
</script>
