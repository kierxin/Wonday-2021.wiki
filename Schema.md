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
| `role`            | string    | indexed                       |
| `project_id`      | integer   | not null, indexed             |
| `created_at`      | timestamp | not null                      |
| `updated_at`      | timestamp | not null                      |

`users` has many-to-many relationships with `tasks`, `teams`, & `projects`

## `tasks`

| column           | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, unique, primary key |
| `creator_id`     | integer   | not null, indexed             |
| `title`          | text      | not null, indexed, max: 200   |
| `type`           | text      | not null, indexed             |
| `start_date`     | datetime  |                               |
| `due_date`       | datetime  | indexed                       |
| `status`         | string    | indexed                       |
| `priority_level` | string    | indexed                       |
| `users_text`     | text      | max: 2000                     |
| `list_id`        | integer   | not null, indexed             |
| `project_id`     | integer   | not null, indexed             |
| `created_at`     | timestamp | not null                      |
| `created_at`     | timestamp | not null                      |

`creator_id` references `users`

## `columns`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `task_id`    | integer   | not null, indexed             |
| `type`       | string    | not null, indexed             |
| `restricted` | boolean   | not null, default: false      |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

index on `[:task_id, :id], unique: true`

## `lists`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `creator_id` | integer   | not null, indexed             |
| `color`      | string    | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

`creator_id` references `users`

## `projects`

| column        | data type | details                       |
|---------------|-----------|-------------------------------|
| `id`          | integer   | not null, unique, primary key |
| `creator_id`  | integer   | not null, indexed             |
| `name`        | string    | not null, indexed             |
| `team_id`     | integer   | not null, indexed             |
| `columns_list`| array     | not null, indexed             |
| `created_at`  | timestamp | not null                      |
| `updated_at`  | timestamp | not null                      |

`creator_id` references `users`
`projects` has a many-to-many relationship with `teams`
`columns_list` 

## `teams`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `leader_id`  | integer   | not null, indexed             |
| `name`       | string    | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

`leader_id` references `users`

## `comments`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `author_id`  | integer   | not null, indexed             |
| `task_id`    | integer   | not null, indexed             |
| `body`       | text      | not null, max: 1000           |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

`author_id` references `users`

## `likes`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `comment_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

## `activities`

| column        | data type | details                       |
|---------------|-----------|-------------------------------|
| `id`          | integer   | not null, unique, primary key |
| `user_id`     | integer   | not null, indexed             |
| `task_id`     | integer   | not null, indexed             |
| `description` | varchar   | not null, indexed             |
| `created_at`  | timestamp | not null                      |
| `updated_at`  | timestamp | not null                      |

## `users_tasks`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `task_id`    | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

joins table

## `users_projects`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

joins table

## `users_teams`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `team_id`    | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

joins table

## `teams_projects`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `team_id`    | integer   | not null, indexed             |
| `project_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

joins table