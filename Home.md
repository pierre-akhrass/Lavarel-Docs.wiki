# Laravel: Deep Dive into Chapters 5 to 10

## Chapter 5: MVC and Introduction to Controllers

This chapter introduces the MVC (Model-View-Controller) architecture at the core of Laravel:

- **Model:** Represents the database and business logic (e.g., `Post` model).
- **View:** Blade templates (`.blade.php`) that render the frontend.
- **Controller:** Middle layer that handles HTTP requests and connects models and views.

Example:

```bash
php artisan make:controller -r Dashboard/PostController -m Post
```

This command creates a resourceful controller with CRUD methods and links it to the `Post` model.

## Chapter 6: Creating a CRUD with MVC

- Use resource controllers (`-r`) to auto-generate CRUD methods.
- Use Blade templates for `index`, `create`, `edit`, `show`, etc.
- Validation using Form Requests (e.g., `StoreRequest`, `PutRequest`).
- Blade templating to list posts and provide UI for actions like create, edit, delete.

Sample Route Declaration:

```php
Route::resource('post', PostController::class);
```

## Chapter 7: Session and Flash Messages

### Flash Messages

- Stored only for one request. Useful to show success/error messages.
- Set with:

```php
return to_route('post.index')->with('status', 'Post created');
```

- Access in Blade:

```blade
@if (session('status'))
    <div class="alert">{{ session('status') }}</div>
@endif
```

### Session Management

- Store: `session(['key' => 'value'])`
- Retrieve: `session('key', 'default')`
- Delete: `session()->forget('key')` or `session()->flush()`

## Chapter 8: Laravel Routing

### Basic Routes

```php
Route::get('/home', [HomeController::class, 'index'])->name('home');
```

### Route Parameters

```php
Route::get('/post/{id}', function($id) {
    return "Post ID: $id";
});
```

Optional parameter:

```php
Route::get('/post/{id?}', function($id = 10) {
    return $id;
});
```

### Grouped Routes

```php
Route::group(['prefix' => 'dashboard'], function () {
    Route::resource('post', PostController::class);
});
```

### Middleware Usage

```php
Route::group(['middleware' => 'auth'], function () {
    // protected routes
});
```

## Chapter 9: Laravel Breeze

Laravel Breeze provides authentication scaffolding:

- Login, register, password reset, and dashboard.
- Integrates with TailwindCSS and Alpine.js.

Installation:

```bash
composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev
```

### Stacks Supported:

- Blade
- Vue (with Inertia.js)
- React (with Inertia.js)

### Middleware Protection

```php
Route::group(['prefix' => 'dashboard', 'middleware' => 'auth'], function () {
    Route::resources([
        'post' => PostController::class,
        'category' => CategoryController::class
    ]);
});
```

### Role-Based Access

Add a `rol` column to `users` table:

```php
$table->enum('rol', ['admin', 'regular'])->default('regular');
```

Use in middleware to restrict access.

## Chapter 10: Common Eloquent Operations

Eloquent is Laravel's ORM:

- **Retrieving Data:**

```php
Post::all();
Post::where('id', 1)->first();
```

- **Inserting Data:**

```php
Post::create(['title' => 'New Post']);
```

- **Updating Data:**

```php
$post = Post::find(1);
$post->title = 'Updated';
$post->save();
```

- **Deleting Data:**

```php
$post->delete();
```

### Query Builder

Alternative to Eloquent:

```php
DB::table('posts')->where('id', 1)->get();
```

---



