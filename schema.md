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
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| owner_id    | string    | not null, indexed, foreign key |
| listing     | string    | not null                       |
| adress      | string    | not null                       |
| city        | string    | not null                       |
| country     | string    | not null                       |
| zip_code    | integer   | not null                       |
| price       | integer   | not null                       |
| description | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on owner_id

## Reservations
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| listing_id    | integer   | not null, indexed, foreign key |
| owner_id      | integer   | not null, indexed, foreign key |
| beg_date      | datetime  | not null                       |
| end_date      | datetime  | not null                       |
| num_of_guests | integer   | not null                       |
| note          | text      |                                |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on owner_id, unique: true
* index on listing_id, unique: true
