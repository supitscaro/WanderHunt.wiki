# Database Schema

## `users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | int       | not null, primary key |
| username        | string    | not null, unique      |
| hashed_password | string    | not null              |
| email           | string    | not null, unique      |
| created_at      | datetime  | not null              |

## `posts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| gallery     | array     | not null              |
| user_id     | int       | not null, foreign key |
| activity_id | int       | not null, foreign key |
| location_id | int       | not null, foreign key |
| created_at  | datetime  | not null              |
- `user_id` references `user` table
- `activity_id` references `activity` table
- `location_id` references `location` table

## `comments`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| content     | text      | not null              |
| user_id     | int       | not null, foreign key |
| post_id     | int       | not null, foreign key |
| created_at  | datetime  | not null              |
- `user_id` references `user` table
- `post_id` references `post` table

## `state`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |

## `activity`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |