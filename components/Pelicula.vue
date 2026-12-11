<script setup>

defineProps(['title','description', 'image', 'year', 'isFavorite'])
defineEmits(['favorite'])
</script>



<template>

    <div class="movie">

      <img :src="image" @error="$event.target.src = '/image.png'" >
      <h1>{{ title }}</h1>
      <p>{{ description }}</p>
      <p>{{ year }}</p>
      <img @click="$emit('favorite')" src="/heart-shape.svg" class="heart" :class="{active :isFavorite}" alt="">
  </div>
</template>

<style>
.heart {
    width: 30px;
    cursor: pointer;
    filter: grayscale(1);
    opacity: 0.4;
  }

  .heart.active {
    filter: none;
    opacity: 1;
    transform: scale(1.1);
  }

</style>