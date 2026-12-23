# FastAPI Blog

A learning project that serves blog posts through Jinja2 templates and a JSON API. Use it to revisit modular routing with FastAPI's `APIRouter`, async SQLAlchemy, Pydantic validation, frontend forms, JWT authentication, ownership-based authorization, and profile picture uploads with Pillow.

## Run locally

From the project root, use `uv` with Python 3.14 or newer.

```bash
uv sync --locked
uv run python -c "import secrets; print(secrets.token_hex(32))"
```

Generate a secret key with the command above and set it in a local `.env` file. The application loads settings from this file, which is ignored by Git.

```dotenv
SECRET_KEY=your_generated_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
MAX_UPLOAD_SIZE_BYTES=5242880
```

Only `SECRET_KEY` is required. The other values shown are the defaults, including a 30-minute access token lifetime and a 5 MiB image upload limit.

```bash
uv run fastapi dev
```

Open [the blog](http://127.0.0.1:8000/), [the registration page](http://127.0.0.1:8000/register), or [the interactive API docs](http://127.0.0.1:8000/docs). The JSON endpoints are grouped under the `users` and `posts` tags.

The app opens `blog.db` in the working directory and creates the `users` and `posts` tables during startup if they are missing. A fresh database starts empty. Existing databases from before the authentication chapter need the new `users.password_hash` column and valid password hashes. `create_all()` creates missing tables and leaves existing schemas as they are.

## Using the blog

- Register with a unique username, email address, and password of at least eight characters.
- Log in with your email and password. The navigation displays your account and the Create Post button after login.
- Create posts using the modal in the navigation. The home and author pages show posts newest first.
- Visit [Account Settings](http://127.0.0.1:8000/account) to update your username or email, preview and upload a profile picture, log out, or delete your account. An unauthenticated visitor is redirected to login by JavaScript.
- The post detail template includes edit and delete modals for the author. A current template error prevents the detail page from rendering (see [Known issues](#known-issues)).
- Password change remains a disabled placeholder in Account Settings.

## Routes

### HTML pages

These routes are hidden from the OpenAPI schema with `include_in_schema=False`.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` or `/posts` | Lists all posts, newest first |
| `GET` | `/posts/{post_id}` | Post detail page (currently returns `500` for an existing post) |
| `GET` | `/{user_id}/posts` | Lists a user's posts |
| `GET` | `/register` | Registration form |
| `GET` | `/login` | Login form |
| `GET` | `/account` | Account Settings |

### JSON API

Routes marked **Bearer** require an access token in the `Authorization` header. Owner-only operations also verify the authenticated user's ID.

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/users` | Public | Registers a user (`201`) |
| `POST` | `/api/users/token` | Public | Verifies credentials and returns a JWT |
| `GET` | `/api/users/me` | Bearer | Returns the authenticated user's private profile |
| `GET` | `/api/users` | Public | Lists public user profiles |
| `GET` | `/api/users/{user_id}` | Public | Returns a public user profile |
| `GET` | `/api/users/{user_id}/posts` | Public | Lists a user's posts, newest first (`404` for an unknown user) |
| `PATCH` | `/api/users/{user_id}` | Bearer, owner | Updates username or email |
| `DELETE` | `/api/users/{user_id}` | Bearer, owner | Deletes the account, its posts, and its custom picture (`204`) |
| `PATCH` | `/api/users/{user_id}/picture` | Bearer, owner | Uploads or replaces a profile picture |
| `DELETE` | `/api/users/{user_id}/picture` | Bearer, owner | Removes the custom picture and returns the updated profile |
| `GET` | `/api/posts` | Public | Lists all posts, newest first |
| `GET` | `/api/posts/{post_id}` | Public | Returns one post |
| `POST` | `/api/posts` | Bearer | Creates a post for the signed-in user (`201`) |
| `PUT` | `/api/posts/{post_id}` | Bearer, author | Replaces title and content |
| `PATCH` | `/api/posts/{post_id}` | Bearer, author | Updates the supplied title or content |
| `DELETE` | `/api/posts/{post_id}` | Bearer, author | Deletes the post (`204`) |

The user collection URL is `/api/users`. Requests to `/api/users/` redirect with `307`. The user-posts API is available under the users router, and the HTML author page uses `/{user_id}/posts`.

## Authentication and authorization

- Registration accepts `username`, `email`, and `password`. Username and email uniqueness checks are case-insensitive, and emails are stored in lowercase. Duplicate values return `400`.
- `auth.py` hashes passwords using pwdlib's recommended Argon2 hasher. The database stores `password_hash`, and neither public nor private response schemas expose it.
- The token endpoint accepts form data with `username` (the user's email) and `password`. It returns `access_token` and `token_type: "bearer"`. The JWT contains the user ID as the `sub` claim and an expiration time as `exp`.
- `CurrentUser` resolves the bearer token to a database user through `get_current_user`. Missing, invalid, or expired tokens return `401`. Authenticated users attempting another user's protected operation receive `403`.
- The browser stores its access token in `localStorage`. `static/js/auth.js` fetches and caches the signed-in user's profile for the navigation and forms, and clears the token on logout.
- `UserPublic` exposes `id`, `username`, `image_file`, and `image_path`. `UserPrivate` adds `email` and is returned for registration, the current user's profile, and account updates. Post responses include `id`, `title`, `content`, `user_id`, `date_posted`, and a nested public `author` profile.

Post creation and full replacement require only `title` and `content`. The logged-in user becomes the author of a new post. The author retains ownership when the post is updated. A partial update applies the fields supplied in the request. Deleting a user also deletes their authored posts through the SQLAlchemy relationship cascade.

## Profile picture uploads

The Account Settings page now includes a file picker, preview, and upload button. The browser uses `FileReader` to preview a selected file and sends it as multipart `FormData` with the field name `file`.

`PATCH /api/users/{user_id}/picture` processes the upload as follows.

1. Verify the bearer token and account ownership.
2. Read the uploaded bytes and check the configured size limit (`MAX_UPLOAD_SIZE_BYTES`, 5 MiB by default). Oversized files and unrecognized images return `400`.
3. Run Pillow image processing in a worker thread with `run_in_threadpool`. Apply EXIF orientation, crop and resize to a 300 × 300 square using Lanczos resampling, and convert RGBA, LA, or palette images to RGB.
4. Save an optimized JPEG at quality 85 with a unique UUID-based filename in `media/profile_pics/`.
5. Update the user's `image_file`, commit the database change, and delete the previous custom image, if present.
6. Return the updated private profile. The browser clears its cached user data and displays the new `image_path`.

The account form advertises JPEG, PNG, GIF, and WebP support. Pillow decodes the uploaded content and saves the resulting still image as JPEG.

To remove a custom picture, send `DELETE /api/users/{user_id}/picture` with the user's bearer token. The handler clears `image_file`, deletes the saved file, and returns the updated profile with `200`. If there is no custom picture, it returns `400`. Picture removal is currently available through the API. The account page provides the upload control.

Users with no custom picture, or whose saved image file is missing, use `/static/profile_pics/default.jpg`. Custom images are served under `/media/profile_pics/`. The regular account PATCH endpoint now updates username and email only.

## How the app fits together

- [`main.py`](main.py) creates the application, manages database startup and shutdown, mounts static files and media, includes routers, renders HTML pages, and handles global HTTP and validation errors.
- [`routers/users.py`](routers/users.py) handles registration, login, user CRUD, user-post queries, and picture upload and removal.
- [`routers/posts.py`](routers/posts.py) handles post CRUD with authentication and ownership checks.
- [`auth.py`](auth.py) provides password hashing, JWT creation and verification, and the current-user dependency.
- [`config.py`](config.py) loads the JWT and upload settings from the environment using Pydantic Settings.
- [`image_utils.py`](image_utils.py) processes uploaded images, generates filenames, saves JPEGs, and removes old files.
- [`database.py`](database.py) configures the async SQLite engine and provides a request-scoped `AsyncSession`.
- [`models.py`](models.py) defines the `User` and `Post` tables, password hashes, user-post relationships, and the computed profile image path. New posts get a UTC timestamp.
- [`schemas.py`](schemas.py) defines request validation, public and private user responses, post responses, and token responses.
- [`templates/`](templates/) contains the home, detail, author, registration, login, account, and error pages. [`layout.html`](templates/layout.html) contains shared navigation, the theme switcher, and the Create Post modal.
- [`static/js/auth.js`](static/js/auth.js) handles browser token storage and current-user requests. [`static/js/utils.js`](static/js/utils.js) provides shared modal and error utilities.
- [`pyproject.toml`](pyproject.toml) declares FastAPI, `sqlalchemy[asyncio]`, `aiosqlite`, `pwdlib[argon2]`, `pyjwt`, `pydantic-settings`, `pillow`, and the `main:app` entry point. [`uv.lock`](uv.lock) records the resolved dependencies.

## Modular routing

The `routers/` package contains two `APIRouter` instances. The main app registers a prefix and documentation tag for each API resource.

```python
from routers import users, posts

app.include_router(users.router, prefix="/api/users", tags=["users"])
app.include_router(posts.router, prefix="/api/posts", tags=["posts"])
```

For example, `@router.get("")` in `users.py` registers `GET /api/users`, and `@router.get("/{post_id}")` in `posts.py` registers `GET /api/posts/{post_id}`. The HTML handlers are defined directly in `main.py`, with their own route paths.

## Async database access

- The database URL is `sqlite+aiosqlite:///./blog.db`. The engine uses `create_async_engine`, and `AsyncSessionLocal` uses `async_sessionmaker` with `expire_on_commit=False` so loaded attributes remain available after a commit.
- During startup, the lifespan context manager opens an async connection and calls `await conn.run_sync(Base.metadata.create_all)`. During shutdown, it calls `await engine.dispose()`.
- Route handlers use `async def` and receive an `AsyncSession` through `Depends(get_db)`. Database operations such as `execute`, `commit`, `refresh`, and `delete` are awaited. Calls such as `db.add()` and `result.scalars().all()` remain synchronous.

### Loading related authors

Post queries in the HTML and API routes use `selectinload(models.Post.author)` to eagerly load the related user. This avoids implicit database I/O during template rendering and Pydantic serialization that can raise `MissingGreenlet` with async SQLAlchemy.

```python
result = await db.execute(
    Select(models.Post)
    .options(selectinload(models.Post.author))
    .order_by(models.Post.date_posted.desc())
)
posts = result.scalars().all()
```

After creating or updating a post, the handlers commit and explicitly reload the author relationship with `await db.refresh(post, attribute_names=["author"])`.

## Known issues

### Post detail page returns `500`

`post.html` calls `url_for(" user_posts_page", user_id=post.author.id)` with a leading space in the route name. The registered name is `user_posts_page`, so rendering an existing post raises `NoMatchFound`. The corresponding JSON endpoint and author listing still work.

### Post PATCH with `null` returns `500`

`PostUpdate` accepts `null` for `title` and `content`, while the database requires both columns to contain a value. The update handler attempts to save an explicitly supplied `null`, which the database rejects. Omit a field to preserve its current value.

### Fixes from earlier chapters

- HTML detail and author routes are registered in `main.py`, resolving the previous API-prefix collision. The author template uses the registered name `user_posts_page`.
- The user-posts API now queries `models.User`, filters the posts by user ID, eager-loads authors, and returns `.scalars().all()`, including an empty list for authors without posts.
- API request validation delegates to `request_validation_exception_handler` and returns `422` for invalid fields or non-integer IDs. API HTTP errors delegate to `http_exception_handler`. Page requests render `error.html` for HTTP and validation errors.
- Raising `HTTPException` for a missing resource produces the actual `404` HTTP status. Removing trailing commas from the earlier duplicate-user queries allows `.scalars().first()` to work on the query results.

## Try the API

With the server running, use `curl -i` to see responses and HTTP status codes. Register a fresh test account with a unique username and email. Replace the example IDs and token with the values returned during the walkthrough. The final requests delete the example picture, post, and account.

```bash
# Register a test account
curl -i http://127.0.0.1:8000/api/users \
  -H 'Content-Type: application/json' \
  -d '{"username":"Siva","email":"siva@example.com","password":"example-password"}'

# Log in using form data, with the email in the username field
curl -i http://127.0.0.1:8000/api/users/token \
  --data-urlencode 'username=siva@example.com' \
  --data-urlencode 'password=example-password'

token='replace-with-returned-access-token'
curl -i http://127.0.0.1:8000/api/users/me \
  -H "Authorization: Bearer $token"

user_id=1 # Replace with the returned user ID
curl -i "http://127.0.0.1:8000/api/users/$user_id"
curl -i http://127.0.0.1:8000/api/users

# Update the username
curl -i -X PATCH "http://127.0.0.1:8000/api/users/$user_id" \
  -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' \
  -d '{"username":"Siva Writes"}'

# Upload a picture (replace the path with an existing local image)
curl -i -X PATCH "http://127.0.0.1:8000/api/users/$user_id/picture" \
  -H "Authorization: Bearer $token" \
  -F 'file=@/path/to/photo.png'

# Create a post as the authenticated user
curl -i http://127.0.0.1:8000/api/posts \
  -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Learning FastAPI","content":"My first post."}'

post_id=1 # Replace with the returned post ID
curl -i http://127.0.0.1:8000/api/posts
curl -i "http://127.0.0.1:8000/api/posts/$post_id"
curl -i "http://127.0.0.1:8000/api/users/$user_id/posts"

# Replace both fields
curl -i -X PUT "http://127.0.0.1:8000/api/posts/$post_id" \
  -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Learning FastAPI CRUD","content":"This post covers full updates."}'

# Change just the title
curl -i -X PATCH "http://127.0.0.1:8000/api/posts/$post_id" \
  -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Learning FastAPI PATCH"}'

# Missing post (404), invalid ID (422), unauthenticated request (401)
curl -i http://127.0.0.1:8000/api/posts/-1
curl -i http://127.0.0.1:8000/api/posts/abc
curl -i http://127.0.0.1:8000/api/users/me

# Remove the example picture if uploaded, then the example post and account
curl -i -X DELETE "http://127.0.0.1:8000/api/users/$user_id/picture" \
  -H "Authorization: Bearer $token"
curl -i -X DELETE "http://127.0.0.1:8000/api/posts/$post_id" \
  -H "Authorization: Bearer $token"
curl -i -X DELETE "http://127.0.0.1:8000/api/users/$user_id" \
  -H "Authorization: Bearer $token"
```
