## `users`

| column name     | data type | details |
|-----------------|-----------|---------|
| `id`              |   int        |  not null, primary key       |
| `username`        |    str       |   not null, indexed, unique      |
| `email`           |    email       |  not null      |
| `real_name`       |    str         |  not null    |
| `birth_date`       |   date        |  not null       |
| `password_digest` |    str       |    not null     |
| `session_token`   |    str       |   not null, indexed, unique   |
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |

* index on `username, unique: true`
* index on `email`
* index on `session_token, unique: true`


## `bands`

| column name     | data type | details |
|-----------------|-----------|---------|
| `id`              |     int      |   not null, primary key      |
| `band_name`     |      str     |        not null, indexed |
|  `date_formed`   |    date    |         |
| `image`         |     asset   |           |
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |

* index on `band_name`

## `songs`

| column name     | data type | details |
|-----------------|------------|---------|
| `id`             | int       | not null, primary key |
| `song_name`     |      str     |        not null, indexed |
|  `date_recorded`   |    date    |         |
| `album_name`       |     str     |        |
| `album_art`        | asset       |      |
| `band_id`        | int        | not null, indexed, foreign key
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |

* `band_id` references `bands`
* index on `band_id`
* index on `song_name`



## `purchased`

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
|`band_id`    | int    | not null, indexed, foreign key|
| `created_at`      |    date       |   not null      |
| `updated_at`      |    date       |    not null     |


* `user_id` references `users`
* `band_id` references `bands`
* index on `[:band_id, :user_id], unique: true`