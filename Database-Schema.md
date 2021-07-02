# Database Schema
## `users`
| column name  |data type |details|  
|---|---|---|
|  id |  integer |  not null, primary key |
|  email |   string|  not null, indexed, unique |
|   fname|   string| not null, indexed  |
|   lname|   string| not null, indexed  |
|   password_digest| string   |  not null |
|   session_token|   string| not null, unique, indexed  |
|   profile_photo_url |string   |not null   |
|   cover_photo_url |string   | not null  |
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
* index on `fname`
* index on `lname`

## `posts`
| column name  |data type |details|  
|---|---|---|
|  id | integer  | not null, primary key  |
|   body|   text| not null  |
|   author_id|  integer | not null, indexed, foreign key  |
|   wall_id|  integer | indexed, foreign key  |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `author_id`
* index on `wall_id`

## `comments`
| column name  |data type |details|  
|---|---|---|
| id  |  integer | not null, primary key  |
|   body|   text|  not null |
|   author_id|  integer |  not null, indexed, foreign key |
|   post_id|integer   | not null, indexed, foreign key  |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `author_id`
* index on `post_id`

## `likes`
| column name  |data type |details|  
|---|---|---|
|  id |integer   |   not null, primary key|
|   user_id| integer  | not null, indexed, foreign key  |
|   likeable_type|  string |  not null |
| likeable_id| integer| not null, indexed, foreign key|
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `user_id`
* index on `likeable_id`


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
|   requester_id | integer  |  not null, indexed, foreign key |
|   requestee_id |  integer |  not null, indexed, foreign key |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
* index on `requester_id`
* index on `requestee_id`