# Workshop :: Domain-Driven Design with [NuxtJS Layer](https://nuxt.com/docs/getting-started/layers)

## Step 1 :: Create project and install tailwind
```
npx nuxi@latest init ddd-layer
cd ddd-layer

npm install -D @nuxtjs/tailwindcss
```

Config file `nuxt.conf.ts`
```
export default defineNuxtConfig({
  devtools: { enabled: true },

  modules: ['@nuxtjs/tailwindcss'],

})
```

## Step 2 :: Edit file `app.vue`
* Create menu of domains
  * Home
  * Users
  * Products

```
<template>
  <div>
    <ul class="flex gap-5 mb-10 bg-gray-800 text-white p-5">
      <li>
        <NuxtLink to="/">Home</NuxtLink>
      </li>
      <li>
        <NuxtLink to="/users">Users</NuxtLink>
      </li>
      <li>
        <NuxtLink to="/products">Products</NuxtLink>
      </li>
    </ul>
    <NuxtPage></NuxtPage>
  </div>
</template>
```

## Step 3 :: Create `pages/index.vue` for Nuxt application
```
<template>
    <div class="h-screen flex items-center justify-center -mt-24">
        <h1 class="text-2xl text-center p-5">
            Index page from NuxtJS application
        </h1>
    </div>
</template>
```

## Step 4 :: Create User domain
* /domains
  * /users
    * /pages
       * /users
         * index.vue
    * nuxt.config.ts
  
File `index.vue`
```
<template>
    <div class="container mx-auto">
        <h1 class="text-5xl mb-5">Users</h1>
        <p class="mb-5">
            Users domain
        </p>
    </div>
</template>
```

File `nuxt.config.ts`
```
export default defineNuxtConfig({
  routeRules: {},
})
```

## Step 5 :: Edit file `nuxt.config.ts` of NuxtJS application
* Try to extends with users and products modules

```
export default defineNuxtConfig({
  devtools: { enabled: true },

  modules: ['@nuxtjs/tailwindcss'],

  extends: ['./domains/users', './domains/products'],
})
```

### Try to create Products domain !!

## Step 6 :: Shared state for all domain
* Pinia

```
npm install pinia @pinia/nuxt
npm i -D @pinia-plugin-persistedstate/nuxt
```

Edit file `nuxt.config.ts` to add pinia module
```
// https://nuxt.com/docs/api/configuration/nuxt-config
export default defineNuxtConfig({
  devtools: { enabled: true },

  modules: ['@nuxtjs/tailwindcss', '@pinia/nuxt', '@pinia-plugin-persistedstate/nuxt'],

  extends: ['./domains/users', './domains/products'],
})
```

### Create `stores/index.ts`
```
import { defineStore } from 'pinia'

export const useStore = defineStore({
    id: 'main',
    state: () => ({
        sharedData: 'default data'
    }),
    actions: {
        updateSharedData(data: string) {
            this.sharedData = data
        }
    },
    getters: {
        getData(state) {
            return state.sharedData
        }
    },
    persist: true,
})
```

### Use store from user domain `index.vue`
```
<script setup lang="ts">
import { useStore } from '~/stores/index'
const store = useStore()
const data = store.getData
</script>

<template>
    <div class="container mx-auto">
        <h1 class="text-5xl mb-5">Users</h1>
        <p class="mb-5">
            Users domain with {{ data }}
        </p>
    </div>
</template>
```

## Step 7 :: Update state from product domain
```
<template>
    <div class="container mx-auto">
        <h1 class="text-5xl mb-5">Products</h1>
        <p class="mb-5">
            Product domain
        </p>
        <button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded" @click="update">Update share data</button>
    </div>
</template>

<script setup lang="ts">
import { useStore } from '~/stores/index'
const store = useStore()

const update = async() => {
    store.updateSharedData('Update from product domain')
    await navigateTo('/users');
}
</script>
```
