<template>
  <v-container class="fill-height d-flex flex-column align-center justify-center">
    <h1>Accueil</h1>
    <v-btn color="primary" @click="goToSettings">
      Aller aux Paramètres
    </v-btn>
  </v-container>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import { useRouter } from 'vue-router'

export default defineComponent({
  setup() {
    const router = useRouter()
    const goToSettings = () => router.push({ name: 'settings' })
    return { goToSettings }
  }
})
</script>
