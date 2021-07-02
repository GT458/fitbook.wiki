# Backend Routes
# HTML
* GET / StaticPagesController#root

# API Endpoints

## `users`

* GET /api/users - return all users
* GET /api/users/:id - returns specified user
* POST /api/users - sign up user
* PATCH /api/users/:id - updates user information


## `session`

* POST /api/session - login session
* DELETE /api/session - logout session


## `posts`

* GET /users/:user_id/posts - returns all posts for specified user
* POST /api/posts - create post
* PATCH /api/posts/:id - edit specified post
* DELETE /api/posts/:id - remove specified post

## `comments`

`note: get for comments is not needed because will be returned with get for posts`
* POST /api/comments - creates a comment
* PATCH /api/comments/:id - edits a comment
* DELETE /api/comments/:id - removes a comment

## `likes`
`note: get for likes is not needed because will be returned with get for posts`
* POST /api/likes - creates a like
* DELETE /api/likes - deletes a like

## `friends`
* POST /api/friends/ - add friend
* DELETE /api/friends/:id - remove friend
 
## `friend_requests`
* POST /api/friend_request/ - send friend request
* DELETE /api/friend_request/:id - remove friend request