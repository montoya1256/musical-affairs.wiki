# **Database Schema**

![Databse schema for musical-affairs](https://github.com/montoya1256/musical-affairs/blob/main/WireFrames/database_schema.png)

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name    |  varchar(50)       | not null         |
| email       | varchar(75)| not null, unique         |
| username    | varchar(50)| not null, unique         |
| profile_pic | varchar(256)| not null |
| birthday | datetime | not null |
| gender | varchar(50)| not null|
| interested_in | varchar(50)| not null |
| hashedPassword    | string       | not null         |
| createdAt  | datetime            | not null         |
| updatedAt  | datetime            | not null         |

* Unique key at `email`
* Unique key at `username`

## `artist`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| photo_url | integer |  |
| name | varchar(100) | not null              |
| api_id | integer| not null, unique         |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* Unique key at `api_id `

## `likedArtist`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| artist_id | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table (Many-to-many)
* `artist_id ` references `artist` table (Many-to-many)
&nbsp;

## `chat`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| sender_id | integer   | not null, foreign key |
| reciever_id | integer   | not null, foreign key           |
| message | text  | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `sender_id ` references `users` table (Many-to-one)
* `reciever_id ` references `users` table (Many-to-one)
&nbsp;
