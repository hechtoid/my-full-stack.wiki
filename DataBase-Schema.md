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
* index on `session_token, unique: true`


| column name     | data type | details |
|-----------------|-----------|---------|
| id              |           |         |
