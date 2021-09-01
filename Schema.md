### `users`

| column            | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | integer   | not null, unique, primary key |
| `email`           | string    | not null, indexed, unique     |
| `password_digest` | string    | not null                      |
| `session_token`   | string    | not null, unique, indexed     |
| `full_name`       | string    | indexed                       |
| `workspace_id`    | integer   | indexed                       |
| `created_at`      | timestamp | not null                      |
| `updated_at`      | timestamp | not null                      |

- `users` has many-to-many relationships with `tasks` & `boards`
- `workspace_id` references `workspaces`

### `tasks`

| column            | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | integer   | not null, unique, primary key |
| `title`           | text      | not null, indexed, max: 200   |
| `start_date`      | datetime  | indexed                       |
| `due_date`        | datetime  | indexed                       |
| `status`          | string    | indexed                       |
| `words_contained` | array     | not null                      |
| `list_id`         | integer   | not null, indexed             |
| `board_id`        | integer   | not null, indexed             |
| `created_at`      | timestamp | not null                      |
| `created_at`      | timestamp | not null                      |

- `list_id` references `lists`
- `board_id` references `boards`
- array is a data type supported by PostgreSQL
- `words_contained` enables easy searching of the task's board; it's just an array containing words that appear in the task's title and columns

### `columns`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `task_id`    | integer   | not null, indexed             |
| `type`       | string    | not null, indexed             |
| `restricted` | boolean   | not null, default: false      |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

- `task_id` references `tasks`
- index on `[:task_id, :id], unique: true`

### `lists`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `creator_id` | integer   | not null, indexed             |
| `color`      | string    | not null, indexed             |
| `board_id`   | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

- `creator_id` references `users`
- `board_id` references `boards`

### `boards`

| column         | data type | details                       |
|----------------|-----------|-------------------------------|
| `id`           | integer   | not null, unique, primary key |
| `creator_id`   | integer   | not null, indexed             |
| `workspace_id` | integer   | not null, indexed             |
| `name`         | string    | not null, indexed             |
| `columns_list` | array     | not null, indexed             |
| `created_at`   | timestamp | not null                      |
| `updated_at`   | timestamp | not null                      |

- `creator_id` references `users`
- `workspace_id` references `workspaces`
- `columns_list` uses a data type (array) that's supported by PostgreSQL

### `comments`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `author_id`  | integer   | not null, indexed             |
| `task_id`    | integer   | not null, indexed             |
| `body`       | text      | not null, max: 1000           |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

- `author_id` references `users`
- `task_id` references `tasks`

### `likes`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `comment_id` | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

- `user_id` references `users`
- `comment_id` references `comments`

### `activities`

| column        | data type | details                       |
|---------------|-----------|-------------------------------|
| `id`          | integer   | not null, unique, primary key |
| `user_id`     | integer   | not null, indexed             |
| `task_id`     | integer   | not null, indexed             |
| `time_ago`    | string    | not null                      |
| `description` | varchar   | not null, indexed             |
| `created_at`  | timestamp | not null                      |
| `updated_at`  | timestamp | not null                      |

- `user_id` references `users`
- `task_id` references `tasks`

### `users_tasks`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `user_id`    | integer   | not null, indexed             |
| `task_id`    | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

- `user_id` references `users`
- `task_id` references `tasks`
- this is a _joins table_

### `workspaces`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `leader_id`  | integer   | not null, indexed             |
| `board_id`   | integer   | not null, indexed             |
| `created_at` | timestamp | not null                      |
| `updated_at` | timestamp | not null                      |

- `leader_id` references `users`
- `board_id` references `boards`
- this is a _joins table_