<script setup>

defineProps(["Image",
    "Title",
    "Year",
    "Rated",
    "Released",
    "Runtime",
    "Genre",
    "Director",
    "Writer",
    "Actors",
     "Plot"])
defineEmits(["close"])

</script>



<template>

    <div class="movie">

        <img :src="Image">
        <h1>{{ Title }}</h1>
        <p>{{ Year }}</p>
        <p>{{ Rated }}</p>
        <p>{{ Released }}</p>
        <p>{{ Runtime }}</p>
        <p>{{ Genre }}</p>
        <p>{{ Director }}</p>
        <p>{{ Writer }}</p>
        <p>{{ Actors }}</p>
        <p>{{ Plot }}</p>
        <button @click.stop="$emit('close')">Close</button>
    </div>
</template>

<style>
</style>