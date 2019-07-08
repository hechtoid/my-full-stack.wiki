## `users`

| column name     | data type | details |
|-----------------|-----------|---------|
| `id`              |   int        |  not null, primary key       |
| `username`        |    str       |   not null, indexed, unique      |
| `email`           |    email       |   indexed    |
| `name`            |    str         |     |
| `location`            |    str         |     |
| `url`            |    str         |     |
| `about`            |    text         |     |
| `artist`        |      bool        |  not null, default: `false`
| `password_digest` |    str       |    not null     |
| `session_token`   |    str       |   not null, indexed, unique   |
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |

* index on `username, unique: true`
* index on `email`
* index on `session_token, unique: true`


## `artists`

| column name     | data type | details |
|-----------------|-----------|---------|
| `id`              |     int      |   not null, primary key      |
| `artist_name`     |      str     |        not null, indexed |
|  `date_formed`   |    date    |         |
| `artist_image`         |     asset   |           |
| `about`             |      text               |
| `album_id`         | int            | foreign key |
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |

* index on `artist_name`
* `album_id` references the album

## `songs`

| column name     | data type | details |
|-----------------|------------|---------|
| `id`             | int       | not null, primary key |
| `song_name`     |      str     |        not null, indexed |
|  `date_recorded`   |    date    |         |
| `album_name`       |     str     |        |
| `album_art`        | asset       |      |
| `artist_id`        | int        | not null, indexed, foreign key
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |

* `artist_id` references `artists`
* index on `artist_id`
* index on `song_name`



## `purchases`

| column name       | data type   | details |
|--------------------|------------|--------|
| `id`        | int       | not null, primary key |
|`user_id`    | int     | not null, indexed, foreign key|
|`song_id`    | int    | not null, indexed, foreign key|
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |


* `user_id` references `users`
* `song_id` references `songs`
* index on `[:song_id, :user_id], unique: true`

## `follows`

| column name       | data type   | details |
|--------------------|------------|--------|
| `id`        | int       | not null, primary key |
|`user_id`    | int     | not null, indexed, foreign key|
|`artist_id`    | int    | not null, indexed, foreign key|
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |


* `user_id` references `users`
* `artist_id` references `artists`
* index on `[:artist_id, :user_id], unique: true`