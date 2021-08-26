# Schema

## `users`

| column       | data type | details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, unique, primary key |
| `email`      | string    | not null, indexed, unique     |
| `first_name` | string    |                               |
| `last_name`  | string    |                               |
| `team_id`    | integer   | not null, indexed             |
| `project_id` | integer   | not null, indexed             |

`users` has many-to-many relationships with `team` & `projects`