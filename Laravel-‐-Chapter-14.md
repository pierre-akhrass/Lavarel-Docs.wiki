
# Chapter 14: Consume REST API from Vue 3

This chapter shows how to integrate a Vue 3 frontend with a Laravel REST API using Sanctum authentication and Oruga UI for styling.

---

## 1. Installing Vue 3 in Laravel

```bash
npm install vue
npm install vue-loader
npm install @vitejs/plugin-vue
```

Update `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [
    vue(),
    laravel({
      input: ['resources/css/app.css', 'resources/js/app.js'],
      refresh: true,
    }),
  ],
});
```

---

## 2. Vue Project Structure

**resources/js/vue/main.js**
```js
import { createApp } from "vue";
import App from "./App.vue";

const app = createApp(App);
app.mount("#app");
```

**resources/js/vue/App.vue**
```vue
<template>
  <div>
    <h1>App</h1>
    <list/>
  </div>
</template>

<script>
import List from "./components/ListComponent.vue";
export default { components: { List } };
</script>
```

---

## 3. Components and Routing

Install Vue Router and Oruga UI:
```bash
npm install vue-router @oruga-ui/oruga-next
```

Define routes in `router.js`:

```js
import { createRouter, createWebHistory } from "vue-router";
import List from './components/ListComponent.vue';
import Save from './components/SaveComponent.vue';

const routes = [
  { name: 'list', path: '/vue', component: List },
  { name: 'save', path: '/vue/save', component: Save },
];
export default createRouter({ history: createWebHistory(), routes });
```

---

## 4. Styling with Tailwind and Oruga

Install Tailwind CSS and Material Design Icons:
```bash
npm install tailwindcss @mdi/font
```

Configure `resources/css/vue.css`:

```css
h1 {
  @apply text-4xl font-bold my-3;
}
```

Use Oruga UI in Vue:

```js
import Oruga from '@oruga-ui/oruga-next';
import '@oruga-ui/theme-oruga/dist/oruga.css';

app.use(Oruga);
```

---

## 5. CRUD with Axios

### List Posts
In `ListComponent.vue`:
```js
mounted() {
  this.listPage();
},
methods: {
  listPage() {
    this.$axios.get('/api/post?page=' + this.currentPage).then(res => {
      this.posts = res.data;
    });
  }
}
```

### Create/Edit Posts
In `SaveComponent.vue`, use Oruga form elements with `v-model`.

```html
<o-field label="Title"><o-input v-model="form.title" /></o-field>
```

Submit data using:
```js
this.$axios.post('/api/post', this.form)
```

### Delete Posts
```js
this.$axios.delete('/api/post/' + this.deletePostRow.row.id);
```

---

## 6. Upload Files

### Backend route
```php
Route::post('post/upload/{post}', [PostController::class, 'upload']);
```

### Frontend
```vue
<o-upload v-model="file" />
```

Handle with:
```js
const formData = new FormData();
formData.append("image", this.file);
this.$axios.post('/api/post/upload/' + this.post.id, formData);
```

---

## 7. Sanctum Authentication

Install Sanctum:
```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

Protect routes:
```php
Route::middleware('auth:sanctum')->group(function () {
  Route::resource('post', PostController::class);
});
```

---

## 8. Vue Auth with Token

Login form:
```vue
<form @submit.prevent="submit">
  <o-input v-model="form.email" />
  <o-input type="password" v-model="form.password" />
  <o-button type="submit">Login</o-button>
</form>
```

On submit:
```js
axios.get('sanctum/csrf-cookie').then(() => {
  axios.post('/api/user/login', this.form).then(res => {
    this.$root.setCookieAuth(res.data);
  });
});
```

Set global token:
```js
axios.defaults.headers.common['Authorization'] = `Bearer ${this.$root.token}`;
```
