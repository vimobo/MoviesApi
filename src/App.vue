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
let searching = ref(true);
let isFull = ref(false);
let results = ref(0);
let favorites = ref(JSON.parse(localStorage.getItem('favorites')) ?? []);

function printMovies() {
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

  searching.value = true;
  fetch("https://www.omdbapi.com/?i=tt3896198&s=" + searchString.value + "=&apikey=" + apiKey + filter.value + "&page=" + pageCount.value)
    .then(data =>  data.json())
    .then(data => {

      results.value = data.totalResults;

      if (data.Search != undefined)
        data.Search.forEach(movie => {
          movies.value.push(movie);
        });
    })
    .finally(() => {
      pageCount.value++,
      searching.value = false
  });
}

onMounted(() => {
  window.addEventListener("scroll", () => {


    if (searching.value)
      return;


    if (window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 100) {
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
  if (!favorites.value.some(f => f.imdbID === movie.imdbID)) {
    favorites.value.push(movie);
    localStorage.setItem("favorites", JSON.stringify(favorites.value));
    console.log(localStorage.getItem("favorites"))
  }
  else {

    favorites.value = favorites.value.filter(f => f.imdbID !== movie.imdbID);
    localStorage.setItem("favorites", JSON.stringify(favorites.value));

  }
}

function printFavorites() {

  movies.value = JSON.parse(localStorage.getItem("favorites"));
  pageCount.value = 1;
  isFull.value = false;
  results.value = favorites.value.length

}

</script>

<template>
  <h1>Movie API</h1>
  <label for="search">Search for a Movie</label>
  <input type="text" name="search" id="searchBar" v-model="searchString" @keyup="printMovies">

  <button @click="loadMovies" id="submit">search</button>
  <h3>Results: </h3>
  <h2>{{ results }}</h2>
  <div>
    <button @click="changeFilter('movie')">Movies</button>
    <button @click="changeFilter('series')">Series</button>
    <button @click="printFavorites()">Favorites</button>
  </div>


  <Detail v-if="movieDetail" @close="closeDetail" :Image=movieDetail.Poster :Title=movieDetail.Title
    :Year=movieDetail.Year :Rated=movieDetail.Rated :Released=movieDetail.Released :Runtime=movieDetail.Runtime
    :Genre=movieDetail.Genre :Director=movieDetail.Director :Writer=movieDetail.Writer :Actors=movieDetail.Actors
    :Plot=movieDetail.Plot>
  </Detail>

  <div id="moviesDiv">
    <Pelicula v-for="movie in movies" :title="movie.Title" :description="movie.Description" :year="movie.Year"
      :image="movie.Poster" :id="movie.Title" @click="searchDetails(movie.Title)"
      :isFavorite="favorites.some(f => f.imdbID === movie.imdbID)" @favorite="toggleFavorite(movie)">

      <img :src="movie.Poster">
      <h1>{{ movie.Title }}</h1>
      <p>{{ movie.Description }}</p>
      <p>{{ movie.Year }}</p>

    </Pelicula>
  </div>
</template>

<style>
/* sin "scoped" para poder dar estilo al body */
body {
  margin: 0;
  padding: 20px 4%;
  background: #141414;
  color: #fff;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}

* {
  box-sizing: border-box;
}

body h1 {
  margin: 0 0 20px;
  font-size: 2.5rem;
  text-transform: uppercase;
  color: #e50914;
}

label {
  margin-right: 10px;
  color: #bbb;
}

#searchBar {
  width: min(350px, 100%);
  margin-right: 10px;
  padding: 10px 14px;
  border: 1px solid #555;
  border-radius: 4px;
  background: #000;
  color: #fff;
  font-size: 1rem;
}

button {
  margin: 0 8px 8px 0;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  background: #333;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #555;
}

#submit {
  background: #e50914;
}

#submit:hover {
  background: #f6121d;
}

/* "Results: 123" en la misma línea */
h3+h2 {
  display: inline-block;
  margin: 0 0 15px 8px;
  font-size: 1.17rem;
}

body h3:has(+ h2) {
  display: inline-block;
  margin: 15px 0;
  color: #bbb;
}

#moviesDiv {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 15px;
  padding: 20px 0;
}
</style>
