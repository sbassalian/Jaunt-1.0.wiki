# Postgres Database Schema

## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null, indexed         |
| last_name       | string    | not null, indexed         |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* has_many reservations

## Listings
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| id                    | integer   | not null, primary key          |
| owner_id              | string    | not null, indexed, foreign key |
| title                 | string    | not null                       |
| adress                | string    | not null                       |
| city                  | string    | not null                       |
| country               | string    | not null                       |
| zip_code              | integer   | not null                       |
| price                 | integer   | not null                       |
| num_guests_available  | integer   | not null                       |
| description           | text      | not null                       |
| created_at            | datetime  | not null                       |
| updated_at            | datetime  | not null                       |

* owner_id belongs to User
* has_many Guests(Users)

## Reservations
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| listing_id    | integer   | not null, indexed, foreign key |
| guest_id      | integer   | not null, indexed, foreign key |
| beg_date      | datetime  | not null                       |
| end_date      | datetime  | not null                       |
| num_of_guests | integer   | not null                       |
| note          | text      |                                |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* listing_id belongs to listing
* guest_id belongs to User


