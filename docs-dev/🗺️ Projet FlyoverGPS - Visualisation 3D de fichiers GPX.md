# 🗺️ Projet FlyoverGPS : Visualisation 3D de fichiers GPX

Ce document décrit le projet **FlyoverGPS**, une application de bureau multiplateforme pour la visualisation 3D de fichiers GPX, axée sur la création d'animations. Le but finale de cette application sera de'avoir un flyover d'une trace gpx.

## Choix techniques.

### Rust / Cargo & Tauri v2

- **Rust** : utilise via `rustup` la **toolchain stable la plus récente**, généralement autour de `1.80+` — ainsi, tu bénéficies des améliorations les plus récentes tout en conservant la stabilité nécessaire pour Tauri.

- Dans ton `Cargo.toml` (dans `src-tauri`), tu peux spécifier :

`[package]
edition = "2021"
rust-version = "1.57"`

`[build-dependencies]
tauri-build = { version = "2.0.0" }`

`[dependencies]
tauri = { version = "2.0.0", features = [] }`

       Cela garantit la compatibilité avec ta version cible de Tauri v2 (version 2.0.0 ou toute version mineure/patch la plus récente



### Node.js & gestion des dépendances

- Utilise la **version LTS la plus récente de Node.js** (aujourd’hui autour de la série **20.x**, par exemple `20.10.0`).

- Vérifie que ton terminal reconnaît bien la version (après un redémarrage si nécessaire) :

`node -v  # ex. v20.10.0
npm -v   # ex. 10.x.x`



### Vue.js et Vuetify

#### Vue.js

- Opte pour **Vue 3**, la version stable largement adoptée et maintenue.

#### Vuetify

- **Vuetify 2.x** est **en fin de vie** (EOL) depuis début 2025 [v2.vuetifyjs.com](https://v2.vuetifyjs.com/en/introduction/roadmap/?utm_source=chatgpt.com)[Kiwee - eCommerce software agency](https://kiwee.eu/techradar/languages-and-frameworks/vuetify?utm_source=chatgpt.com).

- La version **Vuetify 3** est activement supportée, stable et conçue pour **Vue 3**. La plus récente est **3.9.x** (par exemple 3.9.6 paru fin août 2025) [releasealert.dev](https://releasealert.dev/npmjs/_/vuetify?utm_source=chatgpt.com).

- **Donc :** utilise **Vue 3** + **Vuetify 3.9.x** pour garantir une stack moderne et maintenue.

## Pourquoi ces choix ?

- **Rust / Tauri v2** : en utilisant les versions mineures/patch à jour, tu restes compatible tout en profitant des correctifs [Tauri](https://v2.tauri.app/fr/develop/configuration-files/?utm_source=chatgpt.com)[Tauri](https://beta.tauri.app/fr/develop/configuration-files/?utm_source=chatgpt.com).

- **Node.js v20 LTS** est nécessaire pour Tauri v2 (notamment sur certaines distributions Linux), tandis que Node <18 montre des frustrations [GitHub](https://github.com/tauri-apps/tauri/issues/9039?utm_source=chatgpt.com).

- **Vuetify 3**, associé à **Vue 3**, est la voie d’avenir : malgré quelques lacunes dans la documentation ou direction, cette version demeure stable et supportée [vue-plugins.org](https://www.vue-plugins.org/plugins/vuetify?utm_source=chatgpt.com)[releasealert.dev](https://releasealert.dev/npmjs/_/vuetify?utm_source=chatgpt.com)[Kiwee - eCommerce software agency](https://kiwee.eu/techradar/languages-and-frameworks/vuetify?utm_source=chatgpt.com).

---

## Initialisation du projet

### 1️⃣ Créer le projet Vue 3 avec Vite

# Crée le projet et le dossier FlyoverGPS



## FlyoverGPS - Guide de Création et Build du Projet

## Objectif

Créer une application desktop FlyoverGPS avec Tauri v2, Vue 3, Vuetify 3, Vue Router et TypeScript, avec lancement séparé du frontend et génération du build final.

---

## 1️⃣ Créer le projet Vue 3 + Vite + TypeScript

```bash
npm create vite@latest FlyoverGPS -- --template vue-ts
cd FlyoverGPS
```

## 2️⃣ Installer Vuetify 3 + Sass + Vue Router

```bash
npm install vuetify@^3.5.0 sass
npm install vue-router@4
```

## 3️⃣ Installer le plugin Vite pour Vuetify

```bash
npm install vite-plugin-vuetify -D
```

## 4️⃣ Installer Tauri CLI et initialiser Tauri

```bash
npm install @tauri-apps/cli --save-dev
npx tauri init
```

- Suivre les options par défaut

- Lancer front et back séparément pour la stabilité

## 5️⃣ Configurer Vuetify

### 5a – Créer le plugin Vuetify

`src/plugins/vuetify.ts`

```ts
import 'vuetify/styles'
import { createVuetify } from 'vuetify'

export default createVuetify()
```

### 5b – Déclarer le module CSS pour TypeScript

`src/types/vuetify.d.ts`

```ts
declare module 'vuetify/styles'
```

### 5c – Configurer Vite

`vite.config.ts`

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vuetify from 'vite-plugin-vuetify'

export default defineConfig({
  plugins: [
    vue(),
    vuetify({ autoImport: true })
  ],
  server: { port: 5173 }
})
```

## 6️⃣ Configurer le routeur

`src/router/index.ts`

```ts
import { createRouter, createWebHashHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
import SettingsView from '../views/SettingsView.vue'

const routes = [
  { path: '/', name: 'home', component: HomeView },
  { path: '/settings', name: 'settings', component: SettingsView }
]

const router = createRouter({
  history: createWebHashHistory(),
  routes
})

export default router
```

## 7️⃣ Modifier `main.ts`

```ts
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import vuetify from './plugins/vuetify'

createApp(App)
  .use(router)
  .use(vuetify)
  .mount('#app')
```

## 8️⃣ Créer les vues

### `src/views/HomeView.vue`

```vue
<template>
  <v-container class="fill-height d-flex flex-column align-center justify-center">
    <h1>Accueil</h1>
    <v-btn color="primary" @click="goToSettings">Aller aux Paramètres</v-btn>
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
```

### `src/views/SettingsView.vue`

```vue
<template>
  <v-container class="fill-height d-flex flex-column align-center justify-center">
    <h1>Paramètres</h1>
    <v-btn color="secondary" @click="goToHome">Retour à l'Accueil</v-btn>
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
```

## 9️⃣ Modifier `App.vue`

```vue
<template>
  <v-app>
    <router-view />
  </v-app>
</template>
<script lang="ts">
import { defineComponent } from 'vue'
export default defineComponent({ name: 'App' })
</script>
```

## 🔟 Configurer `tauri.conf.json` avec identifiant unique

```json
{
  "$schema": "https://tauri.app/v1/schemas/tauri.schema.json",
  "build": {
    "beforeDevCommand": "npm run dev"
  },
  "bundle": {
    "identifier": "com.flyovergps.app",
    "active": true
  }
}
```

> Remarque : le lancement automatique du frontend n’est pas utilisé ici, front et Tauri sont lancés séparément.

## 1️⃣1️⃣ Lancer le projet pour le développement

```bash
npm run dev       # lance Vite
npx tauri dev     # lance Tauri
```

## 1️⃣2️⃣ Générer et tester le build de production

### 1️⃣2️⃣a – Builder le frontend

```bash
npm run build
```

### 1️⃣2️⃣b – Builder l’application Tauri

```bash
npx tauri build
```

- L’exécutable sera dans `src-tauri/target/release/bundle/<platform>/`

- Lance l’exécutable pour tester la version finale de FlyoverGPS

💡 Astuce : tu peux combiner les deux étapes :

```bash
npm run build && npx tauri build
```

- Build complet frontend + Tauri en une seule commande

---








