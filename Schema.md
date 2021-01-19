# Postgres Database Schema
## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email address   | string    | not null, unique, indexed |
| password digest | string    | not null                  |
| session token   | string    | not null, unique, indexed |
| username        | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* user `has_many` servers `through` `user_servers`
* user `has_many` messages
* user `has_many` channels (as creator)
* user `has_many` servers (as creator)

## `servers`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| link        | string    | not null, unique, indexed |
| direct_message     | boolean   | not null                  |
| creator_id  | integer   | not null, foreign key, indexed|
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* server `has_many` users `through` `user_servers`
* server `belongs_to` a user (creator_id)
* server `has_many` channels

## `channels`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| creator_id  | integer   | not null, foreign key, indexed |
| server_id   | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* channel `has_many` messages
* channel `belongs_to` a user (creator_id)
* channel `belongs_to` a server (server_id)

## `messages`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| channel_id  | integer   | not null, foreign key, indexed |
| author_id   | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* message `belongs_to` user (author_id)
* message `belongs_to` a channel (channel_id)

## `user_servers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| server_id   | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `belongs_to` a user
* `belongs_to` a server
