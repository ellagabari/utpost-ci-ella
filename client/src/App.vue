<script setup>
import { RouterLink, RouterView } from 'vue-router'
import {fakeImport} from 'fake-file.js'
</script>

<template>
  <header>
    <RouterLink to="/guider">Utpost</RouterLink>
  </header>
  <main>
    <RouterView />
  </main>
</template>
