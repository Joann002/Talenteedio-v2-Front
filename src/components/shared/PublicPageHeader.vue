<template>
  <section class="public-page-header">
    <div class="pph-layout" :class="{ 'pph-layout--text-only': !showImage }">
      <div class="pph-copy">
        <span v-if="eyebrow" class="pph-eyebrow">{{ eyebrow }}</span>
        <h1 class="pph-title" :class="{ 'pph-title--full': fullTitle }" :title="title">{{ title }}</h1>
        <p v-if="description" class="pph-description">{{ description }}</p>
        <div v-if="$slots.meta" class="pph-meta"><slot name="meta" /></div>
      </div>
      <div v-if="showImage" class="pph-visual">
        <img :src="image" :alt="imageAlt" width="640" height="400" decoding="async" @error="imageFailed = true" />
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed, ref, watch } from 'vue'

const props = defineProps({
  eyebrow: { type: String, default: '' },
  title: { type: String, required: true },
  description: { type: String, default: '' },
  image: { type: String, default: '' },
  imageAlt: { type: String, default: '' },
  fullTitle: { type: Boolean, default: false },
})

const imageFailed = ref(false)
const showImage = computed(() => Boolean(props.image) && !imageFailed.value)
watch(() => props.image, () => { imageFailed.value = false })
</script>

<style scoped>
.public-page-header {
  --header-navy: #040a5d;
  --header-blue: #192bc2;
  --header-accent: #ffc17a;
  position: relative;
  isolation: isolate;
  overflow: clip;
  color: #fff;
  background: linear-gradient(115deg, var(--header-navy), var(--header-blue));
}
.pph-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
  align-items: center;
  gap: 64px;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 48px 24px;
}
.pph-copy { min-width: 0; }
.pph-eyebrow {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 18px;
  color: var(--header-accent);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
}
.pph-eyebrow::before { content: ''; width: 24px; height: 2px; background: currentColor; flex-shrink: 0; }
.pph-title {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  overflow: hidden;
  overflow-wrap: anywhere;
  margin: 0 0 18px;
  color: #fff;
  font-size: clamp(32px, 4vw, 52px);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -1.2px;
  text-transform: none;
}
.pph-title--full { display: block; -webkit-line-clamp: unset; line-clamp: unset; overflow: visible; }
.pph-description {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  overflow: hidden;
  overflow-wrap: anywhere;
  max-width: 540px;
  margin: 0;
  color: #e1e7ff;
  font-size: 16px;
  line-height: 1.75;
}
.pph-meta { display: flex; flex-wrap: wrap; align-items: baseline; gap: 8px; margin-top: 26px; padding-top: 18px; border-top: 1px solid rgba(255,255,255,.2); color: #e1e7ff; font-size: 13px; }
.pph-meta :deep(strong) { color: #fff; font-size: 26px; font-weight: 700; line-height: 1.2; font-variant-numeric: tabular-nums; }
.pph-visual { min-width: 0; overflow: hidden; border-radius: 18px 18px 48px 18px; }
.pph-visual img { display: block; width: 100%; height: auto; max-height: 264px; aspect-ratio: 8 / 5; object-fit: cover; }
.pph-layout--text-only { grid-template-columns: minmax(0, 1fr); }
.pph-layout--text-only .pph-copy { max-width: 680px; }
@media (max-width: 900px) { .pph-layout { gap: 32px; } }
@media (max-width: 700px) {
  .pph-layout { grid-template-columns: minmax(0, 1fr); gap: 24px; padding: 32px 20px; }
  .pph-title { margin-bottom: 14px; letter-spacing: -.7px; }
  .pph-eyebrow { margin-bottom: 14px; }
  .pph-meta { margin-top: 20px; padding-top: 14px; }
  .pph-visual { border-radius: 14px 14px 36px 14px; }
  .pph-visual img { aspect-ratio: 16 / 7; max-height: 180px; }
}
</style>
