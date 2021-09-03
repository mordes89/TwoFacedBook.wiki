# TwoFacedBook Database Schema

## `users`

| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `email`           | string    | not null, indexed, unique             |
| `password_digest` | string    | not null                              |
| `session_token`   | string    | not null, indexed, unique             |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `user_info`

| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `first_name`      | string    | not null, indexed                     |
| `last_name`       | string    | not null, indexed                     |
| `profile_pic`     | string    |                                       |
| `work`            | text      | indexed                               |
| `school`          | string    | indexed                               |
| `relationship`    | string    | indexed                               |
| `friends`         | string    |                                       |
| `bio`             | text      |                                       |
| `birthday`        | date      | not null                              |
| `user_id`         | integer   | not null, indexed, foreign key        |

+ index on `first_name`, `last_name`, `work`, `school`, `relationship`
+ `user_id` references `users`

## `posts`
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `body`            | text      | not null, limit: 280                  |
| `author_id`       | integer   | not null, indexed, foreign key        |
| `num_likes`       | integer   |                                       |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

+ index on `author_id`
+ `author_id` references `users`

//body might need to be updated to allow for things other than just text

## `replies`
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `body`            | text      | not null, limit: 280                  |
| `author_id`       | integer   | not null, indexed, foreign key        |
| `parent_post_id`  | integer   | indexed, foreign key                  |
| `num_likes`       | integer   |                                       |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

+ index on `author_id`
+ index on `parent_post_id`
+ `author_id` references `users`
+ `parent_post_id` references `posts` 

## `friends`

| column name       | data type | details                              |
|:------------------|:---------:|:-------------------------------------|
| `id`              | integer   | not null, primary key                |
| `friender_id`     | integer   | not null, indexed, foreign key       |
| `friendee_id`     | integer   | not null, indexed, foreign key       |
| `connected`       | boolean   |                                      |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `[:friender_id, :friendee_id], unique: true`
+ index on `friendee_id`
+ `friender_id` references `users`
+ `friendee_id` references `users`


## `likes`

| column name       | data type | details                              |
|:------------------|:---------:|:-------------------------------------|
| `id`              | integer   | not null, primary key                |
| `liker_id`        | integer   | not null, indexed, foreign key       |
| `post_id`         | integer   | indexed, foreign key                 |
| `reply_id`        | integer   | indexed, foreign key                 |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `[:liked_id, :liker_id], unique: true`
+ index on `liker_id`
+ `liker_id` references `users`
+ `post_id` references `replies` or `posts`
+ `reply_id` references `replies` or `replies`



