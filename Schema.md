# Users

| col name        | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

# Restaurants

| col name | data type | details                        |
|----------|-----------|--------------------------------|
| id       | integer   | not null, primary key          |
| name     | string    | not null                       |
| owner_id | integer   | not null, indexed, foreign key |
| description | string | not null                       |
| cuisine | string | not null |

* owner_id references users

# Reservations

| col name      | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| maker_id      | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| time_of_res   | datetime  | not null                       |

* reservations is a joins table
* maker_id references users
* restaurant_id references restaurants

# Reviews

| col name      | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| author_id     | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| title         | string    | not null                       |
| body          | text      | not null                       |
| rating        | integer   | not null                       |

* reviews is a joins table
* author_id references users
* restaurant_id references restaurants