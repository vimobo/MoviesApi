<script setup>
const fallback = import.meta.env.BASE_URL + 'image.png'

const props = defineProps(['title','description', 'image', 'year', 'isFavorite'])
defineEmits(['favorite'])
</script>



<template>

    <div class="movie">

      <img class="cover" :src="image" @error="$event.target.src = fallback" >
      <div class="caption">
        <h3>{{ title }}</h3>
        <p>{{ description }}</p>
        <p>{{ year }}</p>
      </div>
      <img @click.stop="$emit('favorite', props.title)" src="/heart-shape.svg" class="heart" :class="{active :isFavorite}" alt="">
  </div>
</template>

<style scoped>
.movie {
    position: relative;
    aspect-ratio: 2 / 3;
    overflow: hidden;
    border-radius: 6px;
    background: #222;
    cursor: pointer;
    transition: transform 0.3s, box-shadow 0.3s;
  }

  .movie:hover {
    z-index: 2;
    transform: scale(1.1);
    box-shadow: 0 10px 30px #000;
  }

  .cover {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  /* el título solo aparece al pasar el ratón */
  .caption {
    position: absolute;
    inset: auto 0 0 0;
    padding: 40px 10px 10px;
    background: linear-gradient(transparent, rgba(0, 0, 0, 0.95));
    opacity: 0;
    transition: opacity 0.3s;
  }

  .movie:hover .caption {
    opacity: 1;
  }

  .caption h3 {
    margin: 0;
    font-size: 1rem;
  }

  .caption p {
    margin: 4px 0 0;
    font-size: 0.85rem;
    color: #bbb;
  }

  .heart {
    position: absolute;
    top: 8px;
    right: 8px;
    width: 34px;
    padding: 5px;
    border-radius: 50%;
    cursor: pointer;
    opacity: 2;
    filter: invert(0.2);
    filter: contrast(1);
    border: 2px solid white;
  }

  .heart.active {
    filter: invert(1);
    opacity: 1;
    transform: scale(1.1);
  }
</style>
