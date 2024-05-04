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