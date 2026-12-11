<script setup>
import { ref } from 'vue';
import { apiKey } from "./apiKey.js";
import { onMounted } from 'vue';
import Pelicula from '../components/Pelicula.vue';
import Detail from '../components/Detail.vue';

let movies = ref([]);
let movieDetail = ref(null);
let searchString = ref("");
let filter = ref("");
let pageCount = ref(1);
let searching = ref(false);
let isFull = ref(false);
let results = ref(0);
  let favorites = ref([]);

function printMovies() {
  console.log(searchString.value);
  if (searchString.value.length > 3)
    loadMovies();
}

function loadMovies() {
  movies.value = [];
  pageCount.value = 1;
  isFull.value = false;

  searchMovies();
}

function searchMovies() {

  fetch("https://www.omdbapi.com/?i=tt3896198&s=" + searchString.value + "=&apikey=" + apiKey + filter.value + "&page=" + pageCount.value)
    .then(data => data.json())
    .then(data => {
      console.log(data.totalResults)
      results.value = data.totalResults;
      if (data.Search != undefined)
        data.Search.forEach(movie => {
          movies.value.push(movie);
        });

      pageCount.value++;
      console.log("https://www.omdbapi.com/?i=tt3896198&s=" + searchString.value + "=&apikey=" + apiKey + filter.value + "&page=" + pageCount.value);
    });
}

onMounted(() => {
  window.addEventListener("scroll", () => {
    if (window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 50) {
      searchMovies();
    }
  });
});

function changeFilter(filterInput) {
  if (filter.value != "&type=" + filterInput)
    filter.value = "&type=" + filterInput
  else
    filter.value = "";

  loadMovies();
}

function searchDetails(title) {
  fetch("https://www.omdbapi.com/?i=tt3896198&t=" + title + "=&plot=full&apikey=" + apiKey)
    .then(data => data.json())
    .then(data => {
      movieDetail.value = data;
    })

}

function closeDetail() {
  console.log(movieDetail)
  movieDetail.value = null;
}

  function toggleFavorite(movie) {
    if (!favorites.value.some(f => f.imdbID === movie.imdbID)){

      favorites.value.push(movie);
    }
    else {

      favorites.value = favorites.value.filter(f => f.imdbID !== movie.imdbID);
    }
  }


</script>

<template>
  <h1>Movie API</h1>
  <label for="search">Search for a Movie</label>
  <input type="text" name="search" id="searchBar" v-model="searchString" @keyup="printMovies">

  <button @click="loadMovies" id="submit">search</button>
  <h3>Results: </h3>
  <h2>{{ results.value }}</h2>
  <div>
    <button @click="changeFilter('movie')">Movies</button>
    <button @click="changeFilter('series')">Series</button>
  </div>

  <Detail v-if="movieDetail" @close="closeDetail" :Image=movieDetail.Poster :Title=movieDetail.Title :Year=movieDetail.Year :Rated=movieDetail.Rated
    :Released=movieDetail.Released :Runtime=movieDetail.Runtime :Genre=movieDetail.Genre :Director=movieDetail.Director
    :Writer=movieDetail.Writer :Actors=movieDetail.Actors :Plot=movieDetail.Plot>
  </Detail>

  <div id="moviesDiv">
    <Pelicula   v-for="movie in movies" :title="movie.Title" :description="movie.Description" :year="movie.Year"
      :image="movie.Poster" :id="movie.Title" @click="searchDetails(movie.Title)" :isFavorite="favorites.some(f => f.imdbID === movie.imdbID)"  @favorite="toggleFavorite(movie)">

      <img :src="movie.Poster" >
      <h1>{{ movie.Title }}</h1>
      <p>{{ movie.Description }}</p>
      <p>{{ movie.Year }}</p>

    </Pelicula>
  </div>
</template>

<style scoped></style>
