<template>
<div class="wrap">
  <section class="intro">
    <div class="intro-copy"><p class="eyebrow">JOHANNESBURG, SOUTH AFRICA / 2026</p><p class="hello">Hello, I'm</p><h1 class="typed-name" aria-label="Tiisetso Khumalo"><span aria-hidden="true" class="typed-line">{{typedFirst}}<span v-if="phase===0" class="typing-cursor"></span></span><span aria-hidden="true" class="typed-line">{{typedLast}}<span v-if="phase===1" class="typing-cursor"></span><span v-if="phase===2" class="dot">.</span><span v-if="phase===2" class="typing-cursor done"></span></span></h1><p class="role">AI Engineer <span>|</span> Software Developer</p><p class="description">I build AI applications, backend systems and automation tools that solve practical problems. Curious about technology, thoughtful about how it works.</p><div class="intro-links"><a href="#selected" class="btn primary">Explore my work ↘</a><RouterLink to="/about" class="text-link">About me ↗</RouterLink></div></div>
    <figure class="hero-photo"><img src="/images/portrait.jpg" alt="Portrait of Tiisetso Khumalo" @error="photoMissing=true" v-if="!photoMissing"/><div v-else class="photo-fallback" aria-hidden="true">TK.</div><figcaption>SOFTWARE / AI / SYSTEMS</figcaption></figure>
  </section>
  <div class="intro-strip"><span>INDEPENDENT PROJECTS &amp; PROFESSIONAL EXPERIENCE</span><span>PYTHON · TYPESCRIPT · APPLIED AI</span></div>
  <section class="section" id="selected"><div class="section-heading"><div><div class="eyebrow">01 / SELECTED WORK</div><h2>Things I've built<span class="dot">.</span></h2></div><RouterLink class="text-link" to="/work">Project archive ↗</RouterLink></div><div class="project-grid editorial-grid"><ProjectTile v-for="project in featured" :key="project.slug" :project="project"/></div></section>
  <section class="capabilities"><div><div class="eyebrow">02 / PRACTICE</div><h2>Beyond<br/>the code<span class="dot">.</span></h2><p>Building useful software means understanding the problem, making careful decisions and testing what works.</p></div><div class="capability-list"><article><span>01</span><div><h3>AI development</h3><p>LLM applications, API integrations and content workflows.</p></div></article><article><span>02</span><div><h3>Backend engineering</h3><p>Python, FastAPI, REST APIs, PostgreSQL and cloud deployment.</p></div></article><article><span>03</span><div><h3>Quality &amp; automation</h3><p>Enterprise regression testing, debugging and software reliability.</p></div></article></div></section>
  <section class="section credentials"><div class="eyebrow">03 / EDUCATION &amp; CERTIFICATIONS</div><h2>Learning by building<span class="dot">.</span></h2><CredentialList/></section>
  <section class="end-cta"><div class="eyebrow">04 / GET IN TOUCH</div><h2>Let's build something <em>useful.</em></h2><a class="text-link" href="mailto:tiisoh1998@gmail.com">tiisoh1998@gmail.com ↗</a><div class="socials"><a href="https://github.com/TiiCoder28">GitHub ↗</a><a href="https://www.linkedin.com/in/tiisetso-khumalo-605725236">LinkedIn ↗</a></div></section>
</div>
</template>
<script setup>
import {ref,onMounted,onUnmounted} from 'vue'
import {projects} from '../data/projects.js'
import ProjectTile from '../components/ProjectTile.vue'
import CredentialList from '../components/CredentialList.vue'
const photoMissing=ref(false)
const typedFirst=ref('')
const typedLast=ref('')
const phase=ref(0)
let typingTimer
const first='Tiisetso',last='Khumalo'
function finishTyping(){typedFirst.value=first;typedLast.value=last;phase.value=2}
function tick(){
 if(phase.value===0){if(typedFirst.value.length<first.length){typedFirst.value=first.slice(0,typedFirst.value.length+1);typingTimer=setTimeout(tick,110)}else{phase.value=1;typingTimer=setTimeout(tick,180)}}
 else if(typedLast.value.length<last.length){typedLast.value=last.slice(0,typedLast.value.length+1);typingTimer=setTimeout(tick,110)}
 else{finishTyping()}
}
onMounted(()=>{if(window.matchMedia('(prefers-reduced-motion: reduce)').matches){finishTyping()}else{typingTimer=setTimeout(tick,250)}})
onUnmounted(()=>clearTimeout(typingTimer))
const featured=['betbetter','contentforge','smartcart','spendsharp'].map(slug=>projects.find(p=>p.slug===slug)).filter(Boolean)

</script>
<style scoped>
.intro{display:grid;grid-template-columns:1.12fr .88fr;position:relative;min-height:540px;margin-top:40px;background:#191a18;border:1px solid #31332e;overflow:hidden;border-radius:18px;align-items:stretch}
.intro-copy{padding:clamp(25px,5vw,70px);z-index:1;align-self:center}.hello{font-family:Georgia,serif;font-style:italic;font-size:24px;margin:30px 0 0;color:#c8dbab}.intro h1{font-size:clamp(48px,7.3vw,100px);line-height:.94;letter-spacing:-.035em;font-weight:400;margin:8px 0 24px}.role{font-size:clamp(16px,2vw,22px);font-weight:500}.role span{color:#c8dbab}.description{max-width:430px;color:#b6b7ae;line-height:1.8;margin-top:20px}.intro-links{display:flex;gap:22px;flex-wrap:wrap;align-items:center;margin-top:30px}.hero-photo{position:relative;min-height:100%;margin:0;overflow:hidden;background:#20221f}.hero-photo img{width:100%;height:100%;position:absolute;object-fit:cover;object-position:center 30%}.hero-photo:after{content:'';position:absolute;inset:0;background:linear-gradient(90deg,#191a18 0%,transparent 26%),linear-gradient(0deg,#191a18aa,transparent 30%);pointer-events:none}.hero-photo figcaption{position:absolute;bottom:22px;right:24px;z-index:1;font-size:10px;letter-spacing:.14em;color:#e0e1d8}.photo-fallback{position:absolute;inset:0;display:grid;place-items:center;font-size:clamp(80px,16vw,220px);font-family:Georgia,serif;color:#383d34}.intro-strip{display:flex;justify-content:space-between;gap:15px;font-size:10px;letter-spacing:.12em;color:#a9aa9f;padding:17px 0;border-bottom:1px solid #30322d}.editorial-grid{grid-template-columns:repeat(5,minmax(0,1fr));gap:48px 20px}.editorial-grid>*{grid-column:span 2}.editorial-grid>*:nth-child(4n+1),.editorial-grid>*:nth-child(4n+4){grid-column:span 3}.capabilities{display:grid;grid-template-columns:1fr 1fr;gap:70px;border-block:1px solid #363831;padding:65px 0}.capabilities h2{font-size:clamp(36px,5vw,68px);line-height:1;letter-spacing:-.05em;margin:20px 0}.capabilities p{color:#b6b7ae;line-height:1.7}.capability-list article{display:flex;gap:24px;padding:20px 0;border-bottom:1px solid #363831}.capability-list article>span{color:#c8dbab;font-size:12px}.capability-list h3{font-size:22px;margin-bottom:8px}.credential-row{display:flex;justify-content:space-between;gap:20px;padding:20px 0;border-bottom:1px solid #363831}.credential-row span:last-child{color:#b6b7ae}.credentials h2{margin-bottom:30px}.socials{display:flex;gap:24px;margin-top:32px;color:#c8dbab} @media(max-width:700px){.intro{grid-template-columns:1fr;margin-top:18px;min-height:0}.intro-copy{padding:30px 24px}.hero-photo{min-height:350px}.hero-photo:after{background:linear-gradient(180deg,#191a18,transparent 24%)}.intro-strip{flex-direction:column}.editorial-grid{grid-template-columns:1fr;gap:36px}.editorial-grid>*:nth-child(n){grid-column:span 1}.capabilities{grid-template-columns:1fr;gap:25px}.credential-row{font-size:13px}}
.typed-line{display:block;min-height:.94em;white-space:nowrap}.typing-cursor{display:inline-block;width:.045em;height:.75em;margin-left:.045em;background:#c8dbab;vertical-align:baseline;animation:typing-blink .85s steps(1,end) infinite}.typing-cursor.done{animation:typing-fade 1.8s forwards}@keyframes typing-blink{50%{opacity:0}}@keyframes typing-fade{0%,35%{opacity:1}50%,80%{opacity:0}65%{opacity:1}100%{opacity:0}}@media(prefers-reduced-motion:reduce){.typing-cursor{display:none}}
</style>