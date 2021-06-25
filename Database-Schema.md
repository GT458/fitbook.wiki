# Database Schema
## Users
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
## Status
| column name  |data type |details|  
|---|---|---|
|  id | integer  | not null, primary key  |
|   body|   text| not null  |
|   author_id|  integer | not null, indexed, foreign key  |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
## Comments
| column name  |data type |details|  
|---|---|---|
| id  |  integer | not null, primary key  |
|   body|   text|  not null |
|   author_id|  integer |  not null, indexed, foreign key |
|   status_id|integer   | not null, indexed, foreign key  |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
## Likes
| column name  |data type |details|  
|---|---|---|
|  id |integer   |   not null, primary key|
|   user_id| integer  | not null, indexed, foreign key  |
|   post_id|  integer |  not null, indexed, foreign key |
|   comment_id|  integer |  not null, indexed, foreign key |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |
## Friends
| column name  |data type |details|  
|---|---|---|
|  id |integer   | not null, primary key  |
|   user_id1| integer  |  not null, indexed, foreign key |
|   user_id2|  integer |  not null, indexed, foreign key |
|   created_at|datetime   |not null   |
|   updated_at|datetime   |  not null |