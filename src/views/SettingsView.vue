<template>
  <v-container class="fill-height d-flex flex-column align-center justify-center">
    <h1>Paramètres</h1>
    <v-btn color="secondary" @click="goToHome">
      Retour à l'Accueil
    </v-btn>
  </v-container>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import { useRouter } from 'vue-router'

export default defineComponent({
  setup() {
    const router = useRouter()
    const goToHome = () => router.push({ name: 'home' })
    return { goToHome }
  }
})
</script>
