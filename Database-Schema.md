# Database Schema
## Users
| column name  |data type |details|  
|---|---|---|
|  id |  integer |   |
|  email |   string|   |
|   name|   string|   |
|   password_digest| string   |   |
|   session_token|   string|   |
|   birthday|   string|   |
|   gender|   string|   |
|   school|   string|   |
|   city|   string|   |
|   work|   string|   |
|   bio|text   |   |
## Status
| column name  |data type |details|  
|---|---|---|
|  id | integer  |   |
|   body|   text|   |
|   author_id|  integer |   |

## Comments
| column name  |data type |details|  
|---|---|---|
| id  |  integer |   |
|   body|   text|   |
|   author_id|  integer |   |
|   status_id|integer   |   |
## Likes
| column name  |data type |details|  
|---|---|---|
|  id |integer   |   |
|   user_id| integer  |   |
|   post_id|  integer |   |
|   comment_id|  integer |   |
## Friends
| column name  |data type |details|  
|---|---|---|
|  id |integer   |   |
|   user_id1| integer  |   |
|   user_id2|  integer |   |
