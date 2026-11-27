<script setup>
defineProps({
  src: { type: String, required: true },
  alt: { type: String, default: '' },
  credit: { type: String, default: '' },
})

// Vite leaves an absolute public path untouched, so under a non-root base it 404s.
const resolve = (path) => (path.startsWith('/') ? import.meta.env.BASE_URL + path.slice(1) : path)
</script>

<template>
  <figure class="tmpl-figure">
    <img :src="resolve(src)" :alt="alt" />
    <figcaption v-if="credit">{{ credit }}</figcaption>
  </figure>
</template>

<style>
.tmpl-figure {
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: var(--tmpl-quarter);
  min-height: 0;
}

.tmpl-figure img {
  min-height: 0;
  object-fit: contain;
}

.tmpl-figure figcaption {
  color: var(--tmpl-muted);
  font-size: var(--tmpl-caption-size);
}
</style>
