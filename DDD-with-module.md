# Workshop with modules

## Step 1 :: Project structure
* /modules
  * /orders
    * index.ts
    * /pages
      * index.vue
    * /components
      * MyOrder.vue

## Step 2 :: Config your modules to custom pages and components
index.ts
```
import { defineNuxtModule } from '@nuxt/kit'
import { createResolver } from 'nuxt/kit';
const path = require('path')

export default defineNuxtModule({
  meta: {
    name: 'orders',
  },
  setup(options, nuxt) {
  
    const { resolve } = createResolver(import.meta.url);
  
    nuxt.hook('pages:extend', (pages) => {
      pages.push({
        name: 'orders',
        path: '/orders',
        file: resolve(__dirname, './pages/index.vue'),
      });
    });

    nuxt.hook('components:dirs', (dirs) => {
      dirs.push({
        path: path.resolve(__dirname, 'components'),
      })
    })
  }
})
```

## Step 3 :: Add module to your app

Edit file `nuxt.config.ts`
```
export default defineNuxtConfig({
  devtools: { enabled: true },

  modules: ['@nuxtjs/tailwindcss', 
  '@pinia/nuxt', '@pinia-plugin-persistedstate/nuxt', '~/modules/orders/index'],

  extends: ['./domains/users', './domains/products'],

  // Disable SSR
  routeRules: {
    '/orders': { ssr: false },
  },
})
```

## Step 4 :: Create components

MyOrder.vue
```
<template>
    <div class="container mx-auto">
        <p class="mb-5">
            My Order Component with {{ data }}
        </p>
    </div>
</template>

<script setup lang="ts">
import { useStore } from '~/stores/index'
const store = useStore()
const data = store.getData
</script>
```

## Step 5 :: Use stores in modules
```
import { useOrderStore } from '../stores/order'
const orderStore = useOrderStore()
const dataOrder = orderStore.getData
```

Fix to auto load stores
```
import { defineNuxtModule } from '@nuxt/kit'
import { createResolver } from 'nuxt/kit';
const path = require('path')

export default defineNuxtModule({
  meta: {
    name: 'orders',
  },
  setup(options, nuxt) {
  
    const { resolve } = createResolver(import.meta.url);
  
    nuxt.hook('pages:extend', (pages) => {
      pages.push({
        name: 'orders',
        path: '/orders',
        file: resolve(__dirname, './pages/index.vue'),
      });
    });

    nuxt.hook('components:dirs', (dirs) => {
      dirs.push({
        path: path.resolve(__dirname, 'components'),
      })
    });

    nuxt.hook('imports:dirs', (dirs) => {
      dirs.push(
        path.resolve(__dirname, './stores'),
      )
    });
  }
})
```

Use again
```
const orderStore = useOrderStore()
const dataOrder = orderStore.getData
```
