# Database Schema
## `users`
| column name  |data type |details|  
|---|---|---|
|  id |  integer |  not null, primary key |
|  email |   string|  not null, indexed, unique |
|   name|   string| not null  |
|   password_digest| string   |  not null |
|   session_token|   string| not null, unique, indexed  |
|   birthday|   string| not null  |
|   gender|   string|   |
|   school|   string|   |
|   city|   string|   |
|   work|   string|   |
|   bio|text   |   |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
| column name  |data type |details|  
|---|---|---|
|  id | integer  | not null, primary key  |
|   body|   text| not null  |
|   author_id|  integer | not null, indexed, foreign key  |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `author_id`

## `comments`
| column name  |data type |details|  
|---|---|---|
| id  |  integer | not null, primary key  |
|   body|   text|  not null |
|   author_id|  integer |  not null, indexed, foreign key |
|   status_id|integer   | not null, indexed, foreign key  |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `author_id`
* index on `status_id`

## `likes`
| column name  |data type |details|  
|---|---|---|
|  id |integer   |   not null, primary key|
|   user_id| integer  | not null, indexed, foreign key  |
|   post_id|  integer |  not null, indexed, foreign key |
|   comment_id|  integer |  not null, indexed, foreign key |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `user_id`
* index on `post_id`
* index on `comment_id`

## `friends`
| column name  |data type |details|  
|---|---|---|
|  id |integer   | not null, primary key  |
|   user_id1| integer  |  not null, indexed, foreign key |
|   user_id2|  integer |  not null, indexed, foreign key |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `user_id1`
* index on `user_id2`

## `friend_requests`
| column name  |data type |details|  
|---|---|---|
|  id |integer   | not null, primary key  |
|   user_id1| integer  |  not null, indexed, foreign key |
|   user_id2|  integer |  not null, indexed, foreign key |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `user_id1`
* index on `user_id2`