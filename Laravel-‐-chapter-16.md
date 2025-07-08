
# Chapter 16: Gates and Policy (Authorization)
---

## Authentication vs Authorization

- **Authentication**: Verifies identity via credentials (e.g., login).
- **Authorization**: Defines what the user can do in the system (e.g., edit, delete, view).

---

## What is a Gate?

Gates are closures that determine if a user can perform an action.

```php
use Illuminate\Support\Facades\Gate;

Gate::define('update-post', function ($user, $post) {
    return $user->id == $post->user_id;
});
```

### Gate Elements:
1. Uses `Gate` Facade.
2. Defines a key like `'update-post'`.
3. Implements the authorization rule.

---

## Preparing for Gates

1. Create migration:
```bash
php artisan make:migration add_user_id_to_posts_table
```
This will add a foreign key column to an existing table: posts.

2. Define foreign key:
```php
$table->foreignId('user_id')->constrained()->onDelete('cascade');
```
If a user is deleted, all their posts will be deleted automatically (cascade delete).

3. Run fresh migration:
```bash
php artisan migrate:fresh
```
* Drops all tables in the database.

* Recreates them from scratch using all migration files.

* Useful during development, but be careful — it deletes all data.

4. Update `Post` model:
```php
protected $fillable = [..., 'user_id'];
```

5. Update factory (`PostFactory.php`) and seeder (`PostSeeder.php`) to assign `user_id`.

PostFactory.php
```php
use App\Models\User;

public function definition()
{
    return [
        'title' => $this->faker->sentence,
        'content' => $this->faker->paragraph,
        'user_id' => User::factory(), // ← creates a new user and links it
    ];
}
```
PostSeeder.php
```php
Post::factory()->count(10)->create();
```
---

## Using Gates

Define in `AppServiceProvider.php`:
```php
Gate::define('update-post', fn($user, $post) => $user->id == $post->user_id);
```

Use in `PostController.php`:
```php
if (!Gate::allows('update-post', $post)) {
    abort(403);
}
```
This checks authorization — specifically, whether the currently logged-in user is allowed to update a given post.
If they are not authorized, the request is aborted with a 403 Forbidden error.

---

## Using Policies

Use policies to group multiple authorization rules for a model.

### When to Use Policies
- When you need rules for multiple actions on a model.
- For maintainability and clarity.

---

## Creating a Policy

```bash
php artisan make:policy PostPolicy --model=Post
```

Defines methods like:
```php
public function view(User $user, Post $post): bool { return true; }
public function create(User $user): bool { return $user->id > 0; }
public function update(User $user, Post $post): bool { return $user->id == $post->user_id; }
public function delete(User $user, Post $post): bool { return $user->id == $post->user_id; }
```

### Registration
Policies are auto-discovered if:
- Located in `app/Policies`
- Match naming: `PostPolicy` for `Post` model

---

## Using Policy Methods

```php
Gate::allows('update', $post)
```
Returns true if the current user is allowed to perform the 'update' action on the $post.

```
Gate::denies('delete', $post)
```
Returns true if the user is NOT allowed to delete the post.

In controller:
```php
if (!Gate::allows('index', $posts[0])) {
    abort(403);
}
```
This checks if the current user is allowed to perform the 'index' action on the first post in the list ($posts[0]).

---

## Return Responses from Policy

```php
public function update(User $user, Post $post): Response
{
    return $user->id == $post->user_id
        ? Response::allow()
        : Response::deny('You do not own this post.');
}
```

Use:
```php
Gate::inspect('update', $post)
```

---

## Updating Post Creation

User model (`User.php`):
```php
public function posts() {
    return $this->hasMany(Post::class);
}
```

Controller:
```php
$post = new Post($request->validated());
$user = Auth::user();
$user->posts()->save($post);
```

---

## Gate Helper Methods

```php
Gate::check('create', $post)
Gate::any(['update', 'delete'], $post)
Gate::none(['update', 'delete'], $post)

Auth::user()->can('create', $post)
Auth::user()->cannot('create', $post)

Gate::forUser($user)->allows('update-post', $post)
Gate::forUser($user)->denies('update-post', $post)
```

---

## allowIf() and denyIf()

```php
Gate::allowIf(fn(User $user) => $user->isAdmin())
Gate::denyIf(fn(User $user) => !$user->isAdmin())
```

### Equivalent:
```php
function (User $user) {
    return !$user->isAdmin();
}
```

---

## Gate::authorize()

```php
Gate::authorize('update', $post);
```

Throws an exception if not authorized.

---

## before() Method in Policy

Executes before all other policy methods.

```php
public function before(User $user, string $ability): bool|null
{
    if ($user->isAdmin()) {
        return null; // continue to specific rule
    }
    return false; // deny all actions
}
```

---

Laravel Gates and Policies give your application a robust and clean way to handle authorization across models and actions.
