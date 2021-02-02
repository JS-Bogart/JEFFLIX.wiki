# users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on: username, unique: true
* index on: email, unique: true
* index on: session_token, unique: true

# movies
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| year        | integer   | not null                       |
| synopsis    | text      | not null                       |
| director_id | integer   | not null, indexed, foreign key |
* index on: title
* director_id references actors

# actors
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

# castings
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| actor_id    | integer   | not null, foreign key |
| movie_id    | integer   | not null, foreign key |
* actor_id references actors
* movie_id references movies

# genres
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre       | string    | not null, indexed     |
* index on: genre

# movie_genres
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre_id    | integer   | not null, foreign key |
| movie_id    | integer   | not null, foreign key |
* movie_id references movies
* genre_id references genres

# my_list
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| movie_id    | integer   | not null, foreign key |
* user_id references users
* movie_id references movies