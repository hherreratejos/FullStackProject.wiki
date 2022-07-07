## Users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `description`     | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique:true`
- index on `first_name, last_name`
- index on `session_token, unique: true`

## Listings
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null              |
| `host_id`   | integer   | not null, indexed     |
| `adress`    | string    | not null              |
| `state`     | string    | not null              |
| `city`      | string    | not null              |
| `zip_code`  | integer   | not null              |
| `beds`      | integer   | not null              |
| `price`     | integer   | not null              |

- indexed on `host_id`
- `host_id` references `Users`