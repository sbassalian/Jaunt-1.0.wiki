# Postgres Database Schema

## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true

## Listings
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | string    | not null, indexed, unique |
| listing     | string    | not null                  |
| adress      | string    | not null                  |
| city        | string    | not null                  |
| country     | string    | not null                  |
| zip_code    | integer   | not null                  |
| price       | integer   | not null                  |
| description | text      | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on owner_id, unique: true