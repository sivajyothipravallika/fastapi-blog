# FastAPI Blog

A learning project that serves the same blog posts as Jinja2 pages and as a JSON API. Use it to revisit routing, template rendering, Pydantic validation, HTTP error handling, and database access with SQLAlchemy and SQLite.

## Run locally

From the project root, use `uv` with Python 3.14 or newer.

```bash
uv sync --locked
uv run fastapi dev
```

Open [the blog](http://127.0.0.1:8000/) or [the interactive API docs](http://127.0.0.1:8000/docs). The HTML routes use `include_in_schema=False`, so the API docs focus on the JSON endpoints.

The app opens `blog.db` in the working directory and creates the `users` and `posts` tables if they are missing. A fresh database starts empty. Create a user before creating their first post. Committed users and posts persist across app restarts.

## Routes

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/` or `/posts` | Renders the list of blog posts |
| `GET` | `/posts/{post_id}` | Renders one blog post |
| `GET` | `/users/{user_id}/posts` | Renders a user's posts. Currently fails when the user has posts. |
| `POST` | `/api/users` | Creates a user with `201 Created`. A duplicate username or email returns `400`. |
| `GET` | `/api/users/{user_id}` | Returns a user as JSON |
| `GET` | `/api/users/{user_id}/posts` | Declares a JSON list of a user's posts. Currently returns `500`. |
| `GET` | `/api/posts` | Returns all posts as JSON |
| `GET` | `/api/posts/{post_id}` | Returns one post as JSON |
| `POST` | `/api/posts` | Creates a post for an existing user with `201 Created`. An unknown `user_id` returns `404`. |

## How the app fits together

- [`database.py`](database.py) configures the SQLite engine and defines `get_db`, the FastAPI dependency that opens and closes a SQLAlchemy session for each request that uses it.
- [`models.py`](models.py) defines `User` and `Post`. Usernames and email addresses are unique. `Post.user_id` references `User.id`, and the ORM exposes `Post.author` and `User.posts`. New posts get a timestamp generated from the current UTC time.
- [`main.py`](main.py) creates the tables when the app loads and uses SQLAlchemy queries in the HTML and JSON routes. Create handlers add, commit, and refresh new rows before returning them.
- [`schemas.py`](schemas.py) defines the user and post request and response models. `UserCreate` validates `username` and `email`. `PostCreate` currently requires `title`, `content`, `user_id`, and an `author` string inherited from `PostBase`. The handler uses `user_id` to assign the author. `PostResponse` includes `id`, `user_id`, `date_posted`, and the related user as a nested `author` object.
- [`templates/`](templates/) contains the home, post detail, user posts, and error pages. Post templates read the username and profile image from `post.author`. The pages extend [`layout.html`](templates/layout.html), which owns the shared navigation, styles, and theme switcher.
- [`static/`](static/) contains the CSS, icons, profile image, and web manifest. The app mounts it at `/static`.
- [`pyproject.toml`](pyproject.toml) declares the dependencies and the `main:app` entry point. [`uv.lock`](uv.lock) records the resolved dependencies, and [`.gitignore`](.gitignore) keeps the local environment, caches, and editor preferences out of Git.

## Bugs worth revisiting

### `NoMatchFound` when a template calls `url_for`

`url_for` looks up a route by **name**. The stylesheet call `url_for('static', path='css/main.css')` uses the mount named `static` to build `/static/css/main.css`. A missing mount triggers `NoMatchFound` during template rendering, before the browser requests the CSS.

The home template links to the author page with `url_for('user_posts_page', user_id=post.author.id)`, which matches the route's registered name. The user posts template still uses `user_posts`, so rendering fails when it tries to build a link for a post.

### `500` when listing a user's posts through the API

`GET /api/users/{user_id}/posts` references `models.user`, but the ORM class is `models.User`. The second query also calls `select` while the module imports `Select`, and uses `.first()` even though the response model expects a list.

### `AttributeError` when calling `.scalars()`

A trailing comma after `db.execute(...)` turned each duplicate-user lookup result into a one-element tuple. Removing the commas lets `.scalars().first()` return the matching user or `None`.

### `200 OK` when a post is missing

`return HTTPException(...)` hands the exception object to FastAPI as ordinary response data. In the earlier version, the JSON body contained `404` while the HTTP status was still `200`. `raise HTTPException(...)` invokes the exception handler and sets the actual HTTP status.

The current handlers return a JSON error for API requests and render `error.html` for page requests. A missing post produces `404`. An invalid integer ID or an invalid create payload produces `422`.

## Try the behavior yourself

With the server running, create a user and copy the returned `id` into `user_id`. Choose a fresh username and email if you repeat the example. Use `curl -i` to see the HTTP status and response headers alongside the body.

```bash
# Create a user
curl -i http://127.0.0.1:8000/api/users \
  -H 'Content-Type: application/json' \
  -d '{"username":"Siva","email":"siva@example.com"}'

user_id=1 # Replace with the returned user ID
curl -i "http://127.0.0.1:8000/api/users/$user_id"

# Create a post and see its ID, timestamp, and author
curl -i http://127.0.0.1:8000/api/posts \
  -H 'Content-Type: application/json' \
  -d "{\"title\":\"Learning FastAPI\",\"content\":\"My first post.\",\"author\":\"Siva\",\"user_id\":$user_id}"

post_id=1 # Replace with the returned post ID
curl -i "http://127.0.0.1:8000/api/posts/$post_id"
curl -i "http://127.0.0.1:8000/posts/$post_id"

# Missing post and invalid ID
curl -i http://127.0.0.1:8000/api/posts/-1
curl -i http://127.0.0.1:8000/api/posts/abc
curl -i http://127.0.0.1:8000/posts/-1
```

Trace post creation from `PostCreate` through the author lookup and database commit to `PostResponse`. Try an empty `title` to see Pydantic reject the payload with `422`.
