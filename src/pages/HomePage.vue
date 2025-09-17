<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div>
    <h2 class="mb-3">Search Movies</h2>

    <!-- Search Form -->

    <form @submit.prevent="searchMovies" class="mb-3">
      <div class="mb-3">
        <input v-model="query" type="text" class="form-control" placeholder="Enter movie title" required minlength="2">
        <div v-if="error" class="text-danger mt-1">{{ error }}</div>
      </div>
      <button class="btn btn-primary">Search</button>
    </form>

    <div v-if="loading" class="text-info">Loading...</div>
    <div v-if="movies.length" class="row">
      <div class="col-md-4 mb-3" v-for="movie in movies" :key="movie.imdbID">
        <div class="card">
          <img :src="movie.Poster" class="card-img-top" alt="Poster" />
          <div class="card-body">
            <h5 class="card-title">{{ movie.Title }}</h5>
            <p class="card-text">{{ movie.Year }}</p>
          </div>
        </div>
      </div>
    </div>
    <div v-else-if="!loading && searched" class="text-danger">No movies found.</div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const query = ref('')
const movies = ref([])
const loading = ref(false)
const error = ref('')
const searched = ref(false)

async function searchMovies() {
  error.value = ''
  searched.value = true
  if (query.value.length < 2) {
    error.value = 'Enter at least 2 characters'
    return
  }
  loading.value = true
  try {
    const res = await fetch(`https://www.omdbapi.com/?apikey=thewdb&s=${query.value}`)
    const data = await res.json()
    movies.value = data.Search || []
  } catch {
    error.value = 'Failed to fetch movies'
  } finally {
    loading.value = false
  }
}
</script>
