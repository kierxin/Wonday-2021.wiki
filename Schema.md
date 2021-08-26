# Schema

## `users`

| column            | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | integer   | not null, unique, primary key |
| `email`           | string    | not null, indexed, unique     |
| `password_digest` | string    | not null                      |
| `session_token`   | string    | not null, unique, indexed     |
| `full_name`       | string    | indexed                       |
| `team_id`         | integer   | not null, indexed             |
| `role`            | string    |                               |
| `project_id`      | integer   | not null, indexed             |
| `created_at`      | timestamp | not null                      |
| `updated_at`      | timestamp | not null                      |

`users` has many-to-many relationships with `tasks`, `teams`, & `projects`


## `tasks`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `start_date` | datetime  |                               |
| `due_date`   | datetime  | indexed                       |
| `status`     | string    | indexed                       |
| `list_id`    | integer   | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `created_at` | timestamp | not null                      |


## `lists`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `color`      | string    | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |