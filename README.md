## fastapii

A small FastAPI backend that:
1. Uses `fastapi-users` for JWT authentication (email + password flows).
2. Stores uploaded media metadata in an SQL database (async SQLAlchemy).
3. Uploads image files to ImageKit and creates `Post` records.
4. Provides a simple feed and post deletion (owner-only).

The app is started from `main.py` and the API is implemented in `src/server.py`.

## Features

- JWT authentication via `fastapi-users`
- Image upload to ImageKit (`POST /upload`)
- Feed endpoint (`GET /feed`) with owner flag and user email
- Owner-only post deletion (`DELETE /posts/{post_id}`)
- Database tables created on startup

## Requirements

- Python `>= 3.14`
- The project uses async SQLAlchemy + `aiosqlite` (default DB is SQLite).

## Setup

1. Install dependencies:
   - `pip install -e .`
2. Create a `.env` file in the project root (example values are already present in your repo):
   - `IMAGEKIT_PRIVATE_KEY`
   - `IMAGEKIT_PUBLIC_KEY`
   - `IMAGEKIT_URL_ENDPOINT`
   - `DATABASE_URL` (default: `sqlite+aiosqlite:///./video_image.db`)
3. Run the server:
   - `python main.py`

After starting, open:

- `http://localhost:8000/docs` (Swagger UI)

## Configuration

`DATABASE_URL` is consumed by `src/db.py` to create the async SQLAlchemy engine.

On startup, `src/server.py` calls `create_db_and_tables()` which:
- Creates the SQLAlchemy tables (`User`, `Post`)
- Applies a small SQLite migration to ensure `posts` has `file_type` and `file_name` columns

## Authentication

Authentication is provided by `fastapi-users` (JWT).

- JWT auth routes are mounted under `/auth/jwt` (see `src/user.py` and `src/server.py`)
- User management routes are mounted under `/auth` and `/users`

If you use `GET /feed` or `DELETE /posts/{post_id}`, you must include:

- `Authorization: Bearer <your_jwt_token>`

Token lifetime is set in `src/user.py` to `3600` seconds.

## API

### Upload a file

`POST /upload`

- Content type: `multipart/form-data`
- Fields:
  - `file` (required): the uploaded image file
  - `caption` (optional): caption text (defaults to empty string)

Behavior:
- The file is temporarily stored on disk, uploaded to ImageKit via `src/images.py`, then a `Post` is created in the DB.

Important note:
- Your current implementation creates a `Post` without setting `user_id`, but the DB model requires `user_id` to be non-null.
- In practice, this endpoint likely needs to set `post.user_id` from the authenticated user (or change the schema/endpoint logic).

Response example:
- `{"message": "File uploaded successfully", "id": "<post_uuid>"}`

### Get the feed

`GET /feed`

- Requires authentication (`current_active_user`).

Response:
- `{"posts": [...] }`

Each post item includes:
- `id`
- `user_id`
- `caption`
- `url`
- `file_type`
- `file_name`
- `created_at` (ISO string)
- `is_owner` (boolean comparing the post owner to the current user)
- `email` (email for the post owner, if found)

### Delete a post

`DELETE /posts/{post_id}`

- Requires authentication.
- Only the owner of the post can delete it.

Typical errors:
- `404` if the post does not exist
- `403` if the post belongs to a different user

Success response:
- `{"success": true, "message": "Post deleted successfully"}`

## Project structure (high level)

- `main.py`: starts Uvicorn
- `src/server.py`: FastAPI app + route handlers
- `src/user.py`: JWT auth configuration + user manager
- `src/db.py`: SQLAlchemy models + DB session + startup table creation
- `src/images.py`: ImageKit client

## Notes / Production hardening

- `SECRET` in `src/user.py` is hard-coded; in production you should load it from environment variables.
- Consider protecting `/upload` with authentication and setting `user_id` from the current user.
