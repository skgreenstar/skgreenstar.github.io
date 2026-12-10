<script setup>
import {ref, computed} from 'vue'
const resolution=ref(512), patch=ref(2)
const tokens=computed(()=> (resolution.value/8/patch.value)**2)
const fmt=n=>n.toLocaleString('ko-KR')
</script>
<template>
<div class="lab">
<h4>해상도와 Attention 연산량 체험</h4>
<p>VAE 공간 축소 비율 8배를 가정한 예시</p>
<div>이미지 해상도 <button v-for="r in [256,512,1024]" :key="r" :aria-pressed="resolution===r" @click="resolution=r">{{r}}²</button></div>
<div>Patch 크기 <button v-for="p in [1,2,4]" :key="p" :aria-pressed="patch===p" @click="patch=p">{{p}} × {{p}}</button></div>
<div class="stats"><div>이미지 토큰 수 N<strong>{{fmt(tokens)}}</strong></div><div>Attention 점수 개수 N²<strong>{{fmt(tokens*tokens)}}</strong></div></div>
<div v-for="r in [256,512,1024]" :key="r" class="barrow"><span>{{r}}²</span><div class="track"><div :style="{width: (r/1024)**4*100+'%',background:resolution===r?'#0d9488':'#94a3b8'}"></div></div><span>{{fmt((r/8/patch)**4)}}</span></div>
<small>Full Self-Attention의 토큰 간 점수 개수 비교이며 실제 전체 FLOPs나 실행시간은 아닙니다.</small>
</div>
</template>
<style scoped>
.lab{border:1px solid var(--vp-c-divider);border-radius:12px;padding:20px;margin:20px 0}.lab h4{margin:0}.lab button{border:1px solid var(--vp-c-divider);border-radius:8px;padding:5px 12px;margin:5px;color:var(--vp-c-text-1)}.lab button[aria-pressed=true]{background:#0f766e;color:white}.stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin:16px 0}.stats div{background:var(--vp-c-bg-soft);padding:12px;border-radius:8px}.stats strong{display:block;font-size:clamp(17px,3vw,25px);line-height:1.5}.barrow{display:grid;grid-template-columns:50px 1fr 100px;gap:8px;align-items:center;margin:8px 0;font-size:12px}.track{background:var(--vp-c-bg-soft);height:16px;border-radius:4px;overflow:hidden}.track div{height:100%;min-width:2px}.barrow span:last-child{text-align:right}
</style>