<script setup>
import {ref} from 'vue'
const opened=ref([])
const qs=[
['DDPM과 U-Net의 차이는 무엇인가?','DDPM은 이미지 생성 및 학습 방식이고, U-Net은 그 과정에서 필요한 노이즈 등을 예측하는 신경망 아키텍처이다.'],
['U-Net은 왜 U자 구조를 사용하는가?','Downsampling으로 전체 구조를 파악하고 Upsampling으로 공간 해상도를 복원하며 Skip Connection으로 세부 정보를 보존하기 위해서이다.'],
['DiT는 이미지를 어떻게 Transformer에 입력하는가?','이미지 또는 Latent를 Patch로 나누고 Embedding 및 위치 정보를 추가하여 토큰 시퀀스로 입력한다.'],
['adaLN은 왜 사용하는가?','시간과 외부 조건에 따라 내부 특징을 Scaling, Shifting하여 생성 과정에 조건을 반영하기 위해서이다.'],
['Cross-Attention과 Joint Attention의 차이는?','Cross-Attention은 한 모달리티가 다른 모달리티를 참조하며, Joint Attention은 이미지와 텍스트 토큰을 함께 Attention 연산에 참여시킨다.'],
['DiT와 Flow Matching의 차이는 무엇인가?','DiT는 신경망 구조이고 Flow Matching은 확률 분포를 이동시키는 속도장을 학습하는 생성 방식이다.'],
['VAE와 DiT의 역할 차이는?','VAE는 이미지와 Latent 사이의 표현 변환을 담당하고 DiT는 생성 과정에서 필요한 노이즈나 속도 등의 값을 예측한다.']]
function toggle(i){opened.value=opened.value.includes(i)?opened.value.filter(x=>x!==i):[...opened.value,i]}
</script>
<template><div class="quiz"><div class="status">핵심 서술형 문제 7개 <span>{{opened.length}}/7 확인</span></div><progress :value="opened.length" max="7"></progress><div v-for="(q,i) in qs" :key="i" class="item"><button :aria-expanded="opened.includes(i)" @click="toggle(i)">Q{{i+1}}. {{q[0]}} <span>{{opened.includes(i)?'−':'+'}}</span></button><p v-if="opened.includes(i)">{{q[1]}}</p></div></div></template>
<style scoped>
.quiz{border:1px solid var(--vp-c-divider);padding:18px;border-radius:12px;margin:20px 0}.status{display:flex;justify-content:space-between;color:var(--vp-c-text-2);font-size:13px}.quiz progress{width:100%;height:8px;accent-color:#0d9488}.item{border-bottom:1px solid var(--vp-c-divider)}.item:last-child{border:0}.item button{width:100%;text-align:left;display:flex;justify-content:space-between;gap:10px;padding:15px 0;font-weight:600;color:var(--vp-c-text-1)}.item p{background:var(--vp-c-bg-soft);border-radius:8px;padding:12px;margin:0 0 12px}
</style>