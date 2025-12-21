<template>
  <div class="banner">
    <img src="@/assets/IMG.webp" class="rounded d-block" :class="class_img" alt="...">
    <div class="badge-banner d-inline">{{ titulo }}</div>
    <p class="bold">{{ conteudo }}</p>
  </div>
</template>

<script lang="ts" setup>
const props = defineProps<{
  titulo: string;
  conteudo: string;
  class_img?: string;
}>();
</script>

<style lang="css">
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