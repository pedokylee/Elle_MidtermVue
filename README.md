# Elle-vue-midtermExam

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```
——Index.html——

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Movie Finder</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>


——Main.js——

import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')


——Index.js——

import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import About from '../views/About.vue'

const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About }
]

export default createRouter({
  history: createWebHistory(),
  routes
})


——App.vue——

<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
      <div class="container-fluid">
        <a class="navbar-brand" href="#">Movie Finder</a>
        <div>
          <router-link class="btn btn-outline-light me-2" to="/">Home</router-link>
          <router-link class="btn btn-outline-light" to="/about">About</router-link>
        </div>
      </div>
    </nav>
    <div class="container mt-4">
      <router-view />
    </div>
  </div>
</template>

<script setup>
</script>


——Home.vue——

<template>
  <div>
    <h2 class="mb-3">Search Movies</h2>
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
    const res = await fetch(https://www.omdbapi.com/?apikey=thewdb&s=${query.value})
    const data = await res.json()
    movies.value = data.Search || []
  } catch {
    error.value = 'Failed to fetch movies'
  } finally {
    loading.value = false
  }
}
</script>

