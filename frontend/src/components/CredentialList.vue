<template>
<div class="credential-list">
  <p class="evidence-hint">Hover over a qualification to preview results, or select it to view details.</p>
  <div v-for="item in credentials" :key="item.id" class="credential-entry" @mouseenter="hovered=item.id" @mouseleave="hovered=null">
    <button class="credential-trigger" type="button" :aria-expanded="selected===item.id" :aria-controls="'evidence-'+item.id" @click="selected=selected===item.id?null:item.id" @keydown.esc="selected=null;hovered=null">
      <span>{{item.title}}</span><span class="issuer">{{item.issuer}} <span aria-hidden="true">{{selected===item.id?'−':'↗'}}</span></span>
    </button>
    <div v-if="hovered===item.id && selected!==item.id" class="credential-preview" aria-hidden="true">
      <span class="eyebrow">{{item.document}}</span><strong v-if="item.result">{{item.result}}<template v-if="item.score"> · {{item.score}}</template></strong><span v-if="item.modules">{{item.modules.length}} unit standards · all competent</span><span v-else-if="item.passing">Passing score: {{item.passing}}</span><span v-else-if="!item.result">Supporting evidence pending</span>
    </div>
    <section v-if="selected===item.id" :id="'evidence-'+item.id" class="credential-evidence" :aria-label="item.title+' results'">
      <p class="eyebrow">{{item.document}}</p>
      <template v-if="item.result"><h3>{{item.qualification}}</h3><div class="result-line"><strong>{{item.result}}</strong><span v-if="item.score">Score {{item.score}} · Passing score {{item.passing}}</span><span v-if="item.saqa">SAQA ID {{item.saqa}} (qualification reference)</span></div><p v-if="item.date">{{item.date}}</p>
      <div v-if="item.modules" class="module-list"><div v-for="module in item.modules" :key="module[0]" class="module-row"><span><small>{{module[0]}}</small> {{module[1]}}</span><span>Competent (C)</span></div></div>
      <p class="evidence-note">Transcribed from the original results document. Personal identifiers and registration details omitted. Not an official certificate or confirmation of current certification status.</p></template>
      <p v-else>Original certificate has not yet been added.</p>
    </section>
  </div>
</div>
</template>
<script setup>
import {ref} from 'vue'
import {credentials} from '../data/credentials.js'
const selected=ref(null)
const hovered=ref(null)
</script>
<style scoped>
.evidence-hint{color:#b6b7ae;margin:0 0 16px;font-size:15px}.credential-entry{position:relative;border-bottom:1px solid #363831}.credential-trigger{display:flex;justify-content:space-between;align-items:center;gap:20px;text-align:left;width:100%;padding:21px 0;background:none;border:0;cursor:pointer;color:inherit;font:inherit;font-size:18px}.credential-trigger:hover,.credential-trigger:focus-visible{color:#c8dbab}.credential-trigger:focus-visible{outline:2px solid #c8dbab;outline-offset:3px}.issuer{color:#b6b7ae;white-space:nowrap}.credential-preview{display:none;position:absolute;right:0;top:calc(100% - 6px);z-index:5;min-width:235px;max-width:100%;padding:18px;background:#242820;border:1px solid #626d55;box-shadow:0 12px 30px #0006;pointer-events:none}.credential-preview strong{display:block;color:#c8dbab;font-size:24px;margin:8px 0}.credential-preview span{display:block}.credential-evidence{background:#1b1e18;border:1px solid #363831;padding:clamp(16px,3vw,30px);margin:0 0 18px;line-height:1.6}.credential-evidence h3{font-size:24px;margin:8px 0 16px}.result-line{display:flex;flex-wrap:wrap;gap:12px 24px;align-items:center;margin:12px 0}.result-line strong{color:#c8dbab;font-size:24px}.module-list{margin-top:20px}.module-row{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:14px;border-top:1px solid #35372f;padding:9px 0}.module-row small{color:#a9aa9f;margin-right:6px}.module-row span:last-child{color:#c8dbab;font-size:14px}.evidence-note{color:#b6b7ae;font-size:13px;margin-top:20px}@media(hover:hover) and (pointer:fine){.credential-preview{display:block}}@media(max-width:600px){.credential-trigger{font-size:16px;gap:10px}.module-row{font-size:14px}.module-row span:last-child{font-size:12px}}
</style>