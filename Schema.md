# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `songs`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `title`     | string    | not null, indexed              |
| `length`    | integer   | not null                       |
| `artist_id` | integer   | not null, indexed, foreign key |
| `audio`     | binary    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `artist_id` references `users`
* index on `artist_id`

