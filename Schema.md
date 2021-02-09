# `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `movies`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `year`        | integer   | not null                       |
| `synopsis`    | text      | not null                       |
* index on `title`

# `genres`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `genre`       | string    | not null, indexed     |
* index on `genre`

# `movie_genres`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `genre_id`    | integer   | not null, foreign key |
| `movie_id`    | integer   | not null, foreign key |
* `movie_id` references `movies`
* `genre_id` references `genres`

# `my_list`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, foreign key |
| `movie_id`    | integer   | not null, foreign key |
* `user_id` references `users`
* `movie_id` references `movies`