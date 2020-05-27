# Postgres Database Schema
### **`users`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `username`	|   string	|   not null, indexed, unique	|
|   `email`	|   string	|   not null, indexed, unique	|
|   `avatar`	|   string	|   not null, default	|
|   `password_digest`	|   string	|   not null	|
|   `session_token`	|   string	|   not null, indexed, unique	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`



### **`servers`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `name`	|   string	|   not null, indexed, unique	|
|   `image`	|   string	|   not null, default	|
|   `owner_id`	|   integer	|   not null, indexed, foreign key	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `owner_id` references `users`
* index on `name, unique: true`
* index on `owner_id`

### **`servers_users`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|   `server`	|   belongs_to	|   not null, indexed, foreign key	|
|   `user`	|   belongs_to	|   not null, indexed, foreign key	|
|   `user_alias`	|   string	|   not null	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* no `id`
* `user` references `users` though a has_and_belongs_to_many association
* `server` references `servers` though a has_and_belongs_to_many association

### **`channels`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `name`	|   string	|   not null	|
|   `text`	|   boolean	|   not null, default true	|
|   `server_id`	|   integer	|   not null, indexed, foreign key	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `server_id` references `servers`
* `text` allows for future voice channel implementation
* index on `server_id`

### **`conversations`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `first_user_id`	|   integer	|   not null, indexed, foreign key	|
|   `second_user_id`	|   integer	|   not null, indexed, foreign key	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `first_user_id` references `users`
* `second_user_id` references `users`
* index on `first_user_id`
* index on `second_user_id`

### **`messages`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `body`	|   text	|   not null	|
|   `author_id`	|   integer	|   not null, indexed, foreign key	|
|   `messageable`	|   references	|   polymorphic	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


* `author_id` references `users`
* `messageable_id` may reference `channels` or `conversations`
* index on `author_id`
* index on `[messageable_type, messageable_id], unique: true`

### **`mentions`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `message_id`	|   integer	|   not null, indexed, foreign key	|
|   `user_id`	|   integer	|   not null, indexed, foreign key	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `message_id` references `messages`
* `user_id` references `users`
* index on `message_id`
* index on `user_id`

### **`pins`**

|  column name	|   data type	|  details	| 
|:---	        | :---:	|:---	|
|`id`	        |   integer	|   not null, primary key	|
|   `message_id`	|   integer	|   not null, indexed, foreign key	|
|   `channel_id`	|   integer	|   not null, indexed, foreign key	|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `message_id` references `messages`
* `channel_id` references `channels`
* index on `message_id`
* index on `channel_id`