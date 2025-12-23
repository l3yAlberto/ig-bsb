<template>
  <div class="banner">
    <img :src class="rounded d-block" :class="class_img" alt="..." :height :width >
    <div class="badge-banner d-inline">{{ titulo }}</div>
    <p class="bold">{{ conteudo }}</p>
  </div>
</template>

<script lang="ts" setup>
const props = defineProps<{
  height?: string;
  width?: string;
  src: string;
  titulo: string;
  conteudo: string;
  class_img?: string;
}>();
</script>

<style lang="css">
.banner img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

.badge-banner {
  font-size: .8em;
  background-color: #324e9d;
  color: #ffffff;
  padding: .1rem;
  padding-inline: .5rem;
  border-radius: 5px;
  text-align: center;
}

.bold {
  font-weight: bold;
}
</style>