# Postgres Database Schema

### **`users`**

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null                  |
| `discriminator`   |  integer  | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `avatar`          |  string   | not null, default         |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `discriminator, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

### **`user_relationships`**

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `user1_id`   |  integer  | not null, indexed, foreign key |
| `user2_id`   |  integer  | not null, indexed, foreign key |
| `type`       |  string   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user1_id` and `user2_id` reference `users`
- `user1_id` must be less than `user2_id`
- `type` can be either `friend` or `block`
- index on `user1_id`
- index on `user2_id`

### **`servers`**

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `name`       |  string   | not null, indexed, unique      |
| `image`      |  string   | not null, default              |
| `owner_id`   |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `owner_id` references `users`
- index on `name, unique: true`
- index on `owner_id`

### **`memberships`**

| column name     | data type  | details                        |
| :-------------- | :--------: | :----------------------------- |
| `id`            |  integer   | not null, primary key          |
| `user_id`       |  integer   | not null, indexed, foreign key |
| `user_alias`    |   string   | can be null                    |
| `subscribeable` | references | polymorphic                    |
| `created_at`    |  datetime  | not null                       |
| `updated_at`    |  datetime  | not null                       |

- `user_id` references `users`
- `subscribeable_id` may reference `servers` or `conversations`
- `user_alias` is `null` when `subscribeable_type` is `conversation`
- index on `user_id`
- index on `[subscribeable_type, subscribeable_id, user_id], unique: true`

### **`channels`**

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `name`       |  string   | not null                       |
| `text`       |  boolean  | not null, default true         |
| `server_id`  |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `server_id` references `servers`
- `text` allows for future voice channel implementation
- index on `server_id`

### **`conversations`**

| column name      |    data type    | details                        |
| :--------------- | :-------------: | :----------------------------- |
| `id`             |     integer     | not null, primary key          |
| `created_at`     |    datetime     | not null                       |
| `updated_at`     |    datetime     | not null                       |

- `id` only

### **`messages`**

| column name   | data type  | details                        |
| :------------ | :--------: | :----------------------------- |
| `id`          |  integer   | not null, primary key          |
| `body`        |    text    | not null                       |
| `author_id`   |  integer   | not null, indexed, foreign key |
| `messageable` | references | polymorphic                    |
| `created_at`  |  datetime  | not null                       |
| `updated_at`  |  datetime  | not null                       |

- `author_id` references `users`
- `messageable_id` may reference `channels` or `conversations`
- index on `author_id`
- index on `[messageable_type, messageable_id], unique: true`

### **`mentions`**

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `message_id` |  integer  | not null, indexed, foreign key |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `message_id` references `messages`
- `user_id` references `users`
- index on `message_id`
- index on `user_id`

### **`pins`**

| column name  | data type  | details                        |
| :----------- | :--------: | :----------------------------- |
| `id`         |  integer   | not null, primary key          |
| `message_id` |  integer   | not null, indexed, foreign key |
| `pinnable`   | references | polymorphic                    |
| `created_at` |  datetime  | not null                       |
| `updated_at` |  datetime  | not null                       |

- `message_id` references `messages`
- `pinnable_id` can reference `channels` or `conversations`
- index on `message_id`
- index on [`pinnable_type`, `pinnable_id`], unique: true
