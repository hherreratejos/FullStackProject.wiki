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
| `address`    | string    | not null              |
| `lat`      | integer   | not null              |
| `lng`      | integer   | not null              |
| `state`     | string    | not null              |
| `city`      | string    | not null              |
| `zip_code`  | integer   | not null              |
| `beds`      | integer   | not null              |
| `price`     | integer   | not null              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- indexed on `host_id`
- `host_id` references `Users`

## Bookings
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `start_date` | datetime  | not null              |
| `end_date`   | datetime  | not null              |
| `num_people` | integer   | not null              |
| `guest_id`   | integer   | not null, indexed              |
| `listing_id` | integer   | not null, indexed              |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `listing_id` references `Listings`
- `guest_id` references `Users`
- index on `listing_id, guest_id`

## Reviews
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `body`          | string    | not null              |
| `cleanliness`   | integer   | not null              |
| `communication` | integer   | not null              |
| `check_in`      | integer   | not null              |
| `accuracy`      | integer   | not null              |
| `location`      | integer   | not null              |
| `value`         | integer   | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
| `listing_id`    | integer   | not null, indexed              |

- `listing_id` references `Listings`
- index on `listing_id`