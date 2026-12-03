<template>
  <div class="wrap page-top about-layout">
    <div>
      <div class="eyebrow">THE PERSON BEHIND THE WORK</div>
      <h1 class="page-title">Hello, I'm Tiisetso<span class="dot">.</span></h1>
      <p class="page-intro">I build AI applications, backend services and practical software for real-world needs. My experience includes independent product development, client delivery and enterprise regression testing in financial services.</p>
      <p>I'm drawn to thoughtful systems: technology that reduces friction, connects people and information, and makes everyday tasks easier.</p>
      <h2>Areas I work in</h2>
      <p>Applied AI &amp; LLM integration · Python and FastAPI · REST APIs · Databases · Cloud deployment · Enterprise QA and automation.</p>
      <RouterLink class="text-link" to="/contact">Let's connect ↗</RouterLink>
    </div>
    <figure class="about-portrait">
      <img src="/images/portrait.jpg" alt="Professional portrait of Tiisetso Khumalo, wearing glasses and a dark blazer" width="800" height="1200" loading="eager" @error="$event.target.style.display='none'" />
      <figcaption class="eyebrow mt-3">TIISETSO KHUMALO / JOHANNESBURG</figcaption>
    </figure>
  </div>
</template>

<script setup>
// No application state required for this page.
</script>

<style scoped>
.about-portrait img { width: 100%; height: auto; aspect-ratio: 2 / 3; object-fit: cover; object-position: center 26%; background: #e8e5dc; }
</style>
