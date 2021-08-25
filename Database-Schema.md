# TwoFacedBook Database Schema

## `users`

| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `email`           | string    | not null, indexed, unique             |
| `first_name`      | string    | not null, indexed                     |
| `last_name`       | string    | not null, indexed                     |
| `password_digest` | string    | not null                              |
| `session_token`   | string    | not null, indexed, unique             |
| `bio`             | text      |                                       |
| `birthday`        | date      | not null                              |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

+ index on `email, unique: true`
+ index on `first_name`, `last_name`
+ index on `session_token, unique: true`


## `posts`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `body`            | text      | not null, limit: 280              |
| `author_id`       | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `author_id`
+ `author_id` references `users`

//body might need to be updated to allow for things other than just text

## `replies`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `body`            | text      | not null, limit: 280              |
| `author_id`       | integer   | not null, indexed, foreign key    |
| `parent_post_id`  | integer   | indexed, foreign key              |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `author_id`
+ index on `parent_post_id`
+ `author_id` references `users`
+ `parent_post_id` references `posts` 

## `friends`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `friender_id`     | integer   | not null, indexed, foreign key    |
| `friendee_id`     | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `[:friender_id, :friendee_id], unique: true`
+ index on `friendee_id`
+ `friender_id` references `users`
+ `friendee_id` references `users`

// We don't need a separate index for `friender_id` because indexing on multiple columns together also gives us the benefit of having indexed on the first column


## `likes`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `liker_id`        | integer   | not null, indexed, foreign key    |
| `liked_id`     | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `[:liked_id, :liker_id], unique: true`
+ index on `liker_id`
+ `liker_id` references `users`
+ `liked_id` references `replies` or `posts`


