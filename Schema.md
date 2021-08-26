# Schema

## `users`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `email`      | string    | not null, indexed, unique     |
| `email`      | string    | not null, indexed, unique     |
| `first_name` | string    |                               |
| `last_name`  | string    |                               |
| `team_id`    | integer   | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

`users` has many-to-many relationships with `tasks`, `teams`, & `projects`

## `tasks`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `start_date` | datetime  |                               |
| `due_date`   | datetime  |                               |
| `status`     | string    |                               |
| `group_id`   | integer   | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp |                               |
| `created_at` | timestamp |                               |