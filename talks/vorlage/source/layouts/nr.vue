<script setup>
import NrProgress from '../components/NrProgress.vue'
import sections from '../progress-sections.json'
const base = import.meta.env.BASE_URL
</script>
<template>
  <div class="slidev-layout nr">
    <a class="nr-logo" href="https://www.lufox.de/" aria-label="Lufox Digital GmbH"><img class="nr-logo-light" :src="base + 'lufox_kopf_schwarz-blau.svg'" alt="Lufox Digital GmbH" /><img class="nr-logo-dark" :src="base + 'lufox_horizontal_blau-weiss.svg'" alt="Lufox Digital GmbH" /></a>
    <div class="nr-content"><slot /></div>
    <NrProgress :sections="sections" />
  </div>
</template>
