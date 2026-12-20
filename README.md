# FastAPI Blog

A learning project that serves the same blog posts as Jinja2 pages and as a JSON API. Use it to revisit routing, template rendering, Pydantic validation, HTTP error handling, and asynchronous database access with SQLAlchemy, SQLite, and aiosqlite.

## Run locally

From the project root, use `uv` with Python 3.14 or newer.

```bash
uv sync --locked
uv run fastapi dev
```

Open [the blog](http://127.0.0.1:8000/) or [the interactive API docs](http://127.0.0.1:8000/docs). The HTML routes use `include_in_schema=False`, so the API docs focus on the JSON endpoints.

The app opens `blog.db` in the working directory using the async SQLite driver and creates the `users` and `posts` tables during startup if they are missing. A fresh database starts empty. Create a user before creating their first post. Committed users and posts persist across app restarts.

## Routes

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/` or `/posts` | Renders the list of blog posts |
| `GET` | `/posts/{post_id}` | Renders one blog post |
| `GET` | `/users/{user_id}/posts` | Renders a user's posts. Currently fails when the user has posts. |
| `POST` | `/api/users` | Creates a user with `201 Created`. A duplicate username or email returns `400`. |
| `GET` | `/api/users/` | Returns all users as JSON |
| `GET` | `/api/users/{user_id}` | Returns a user as JSON |
| `PATCH` | `/api/users/{user_id}` | Updates the username, email, or profile image |
| `DELETE` | `/api/users/{user_id}` | Deletes the user and their posts with `204 No Content` |
| `GET` | `/api/users/{user_id}/posts` | Declares a JSON list of a user's posts. Currently returns `500`. |
| `GET` | `/api/posts` | Returns all posts as JSON |
| `GET` | `/api/posts/{post_id}` | Returns one post as JSON |
| `POST` | `/api/posts` | Creates a post for an existing user with `201 Created`. An unknown `user_id` returns `404`. |
| `PUT` | `/api/posts/{post_id}` | Replaces the title, content, and author assignment and returns the updated post |
| `PATCH` | `/api/posts/{post_id}` | Updates the supplied title or content and returns the updated post |
| `DELETE` | `/api/posts/{post_id}` | Deletes the post with `204 No Content` |

## Update and delete behavior

- User updates accept `username`, `email`, and `image_file`. Supplied usernames and emails must be unique. A duplicate returns `400`.
- Post creation and full replacement both require `title`, `content`, `user_id`, and an `author` string. The `user_id` sets the author, and a replacement can assign the post to a different existing user. A partial post update accepts `title` and `content` independently. Omit either field to preserve its value.
- Updating or deleting an unknown user or post returns `404`. Both delete endpoints return an empty response body on success. Deleting a user also deletes every post they authored.

### Profile images

User responses include `image_file` and the browser-ready `image_path`. To choose a custom image, place it in `media/profile_pics/` and pass its filename as `image_file` in a user PATCH request. The API returns `400` for a missing file or an invalid filename.

Omit `image_file` to keep the current selection, or send `{"image_file": null}` to restore the default. If the saved image is missing, `image_path` falls back to `/static/profile_pics/default.jpg`.

## How the app fits together

- [`database.py`](database.py) configures the async SQLite engine and defines `get_db`, the FastAPI dependency that opens and closes an `AsyncSession` for each request that uses it.
- [`models.py`](models.py) defines `User` and `Post`. Usernames and email addresses are unique. `Post.user_id` references `User.id`, and the ORM exposes `Post.author` and `User.posts`. New posts get a timestamp generated from the current UTC time.
- [`main.py`](main.py) manages database startup and shutdown through FastAPI's lifespan context manager. Its async HTML and JSON routes await database queries, commits, refreshes, and deletes.
- [`schemas.py`](schemas.py) defines the user and post request and response models. `UserCreate` validates `username` and `email`. `PostCreate` currently requires `title`, `content`, `user_id`, and an `author` string inherited from `PostBase`. The handler uses `user_id` to assign the author. `PostResponse` includes `id`, `user_id`, `date_posted`, and the related user as a nested `author` object.
- [`templates/`](templates/) contains the home, post detail, user posts, and error pages. Post templates read the username and profile image from `post.author`. The pages extend [`layout.html`](templates/layout.html), which owns the shared navigation, styles, and theme switcher.
- [`static/`](static/) serves CSS, icons, the default profile image, and the web manifest under `/static`. [`media/profile_pics/`](media/profile_pics/) serves custom profile images under `/media/profile_pics/`.
- [`pyproject.toml`](pyproject.toml) declares FastAPI, `sqlalchemy[asyncio]>=2.1.10`, `aiosqlite>=0.22.1`, and the `main:app` entry point. [`uv.lock`](uv.lock) records the resolved dependencies, including SQLAlchemy's `greenlet` dependency, and [`.gitignore`](.gitignore) keeps the local environment, caches, and editor preferences out of Git.

## Async database access

- The database URL is now `sqlite+aiosqlite:///./blog.db`. The engine uses `create_async_engine`, and `AsyncSessionLocal` is configured with `async_sessionmaker` and `expire_on_commit=False` so loaded attributes remain available after a commit.
- During startup, the lifespan context manager opens an async connection and calls `await conn.run_sync(Base.metadata.create_all)` to create the tables. During shutdown, it calls `await engine.dispose()` to release database connections.
- Route handlers use `async def` and receive an `AsyncSession` through `Depends(get_db)`. Database operations such as `execute`, `commit`, `refresh`, and `delete` are awaited. Calls such as `db.add()` and `result.scalars().all()` remain synchronous.

### Loading related authors

The post pages and the main post API read endpoints use `selectinload(models.Post.author)` to eagerly load each post's related user. This makes the author available when Jinja2 renders the username and image or Pydantic builds a nested `UserResponse`, avoiding implicit database I/O that can raise `MissingGreenlet` with async SQLAlchemy.

For example, the post list loads both posts and their authors before returning the result.

```python
result = await db.execute(
    Select(models.Post).options(selectinload(models.Post.author))
)
posts = result.scalars().all()
```

After creating or updating a post, the handlers commit and explicitly load the author relationship with `await db.refresh(post, attribute_names=["author"])`. This ensures the response includes the nested author, including after a PUT request changes the author assignment.

## Bugs worth revisiting

### `NoMatchFound` when a template calls `url_for`

`url_for` looks up a route by **name**. The stylesheet call `url_for('static', path='css/main.css')` uses the mount named `static` to build `/static/css/main.css`. A missing mount triggers `NoMatchFound` during template rendering, before the browser requests the CSS.

The home template links to the author page with `url_for('user_posts_page', user_id=post.author.id)`, which matches the route's registered name. The user posts template still uses `user_posts`, so rendering fails when it tries to build a link for a post.

### `500` when listing a user's posts through the API

`GET /api/users/{user_id}/posts` references `models.user`, but the ORM class is `models.User`. The second query also calls `select` while the module imports `Select`, and uses `.first()` even though the response model expects a list. The query also needs `selectinload(models.Post.author)` to load the nested author data asynchronously.

### `500` when an API request fails validation

The exception handlers are now async. For API HTTP errors, the app delegates to FastAPI's built-in `http_exception_handler`, preserving the status code, JSON error details, and any exception headers.

The API validation branch currently calls `http_exception_handler` too. A `RequestValidationError` lacks the `status_code` attribute that this handler expects, so invalid API payloads and non-integer path IDs return `500`. The imported `request_validation_exception_handler` is the appropriate handler to return FastAPI's normal `422` JSON response. Invalid page requests still render `error.html` with status `422`.

### `500` when a post PATCH sends `null`

`PostUpdate` accepts `null` for `title` and `content`, but the database requires both columns to contain a value. The update handler tries to save the supplied `null` and the database rejects it. Omit a field to keep its existing value.

### `AttributeError` when calling `.scalars()`

A trailing comma after `db.execute(...)` turned each duplicate-user lookup result into a one-element tuple. Removing the commas lets `.scalars().first()` return the matching user or `None`.

### `200 OK` when a post is missing

`return HTTPException(...)` hands the exception object to FastAPI as ordinary response data. In the earlier version, the JSON body contained `404` while the HTTP status was still `200`. `raise HTTPException(...)` invokes the exception handler and sets the actual HTTP status.

The current HTTP exception handler returns a JSON error for API requests and renders `error.html` for page requests. A missing post in either type of request produces `404`.

## Try the behavior yourself

With the server running, use `curl -i` to see the HTTP status and response headers alongside the body. Choose a fresh username and email if you repeat the example. Use only the user and post IDs created in this walkthrough. The last two requests delete those records, and deleting the user also removes any other posts they authored.

```bash
# Create a user
curl -i http://127.0.0.1:8000/api/users \
  -H 'Content-Type: application/json' \
  -d '{"username":"Siva","email":"siva@example.com"}'

user_id=1 # Replace with the returned user ID
curl -i "http://127.0.0.1:8000/api/users/$user_id"
curl -i http://127.0.0.1:8000/api/users/

# Update the username and reset the profile image
curl -i -X PATCH "http://127.0.0.1:8000/api/users/$user_id" \
  -H 'Content-Type: application/json' \
  -d '{"username":"Siva Writes","image_file":null}'

# Create a post and see its ID, timestamp, and author
curl -i http://127.0.0.1:8000/api/posts \
  -H 'Content-Type: application/json' \
  -d "{\"title\":\"Learning FastAPI\",\"content\":\"My first post.\",\"author\":\"Siva Writes\",\"user_id\":$user_id}"

post_id=1 # Replace with the returned post ID
curl -i http://127.0.0.1:8000/api/posts
curl -i "http://127.0.0.1:8000/api/posts/$post_id"
curl -i "http://127.0.0.1:8000/posts/$post_id"

# Replace the post using the full payload
curl -i -X PUT "http://127.0.0.1:8000/api/posts/$post_id" \
  -H 'Content-Type: application/json' \
  -d "{\"title\":\"Learning FastAPI CRUD\",\"content\":\"This post now covers full updates.\",\"author\":\"Siva Writes\",\"user_id\":$user_id}"

# Change just the title
curl -i -X PATCH "http://127.0.0.1:8000/api/posts/$post_id" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Learning FastAPI PATCH"}'

# Missing post (404) and invalid IDs (API 500, page 422)
curl -i http://127.0.0.1:8000/api/posts/-1
curl -i http://127.0.0.1:8000/api/posts/abc
curl -i http://127.0.0.1:8000/posts/-1
curl -i http://127.0.0.1:8000/posts/abc

# Delete the example post and user
curl -i -X DELETE "http://127.0.0.1:8000/api/posts/$post_id"
curl -i -X DELETE "http://127.0.0.1:8000/api/users/$user_id"
```

Trace post creation from `PostCreate` through the awaited author lookup, database commit, and explicit author refresh to `PostResponse`. Try an empty `title` in a create request to reproduce the API validation handler issue described above.
