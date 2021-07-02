# Backend Routes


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

* GET /api/posts - returns all posts
* POST /api/posts - create post
* PATCH /api/posts/:id - edit specified post
* DELETE /api/posts/:id - remove specified post

## `comments`



`note: get for comments is not need because will be returned with get for posts`
POST /api/comments - creates a comment
PATCH /api/comments/:id - edits a comment
DELETE /api/comments/:id - removes a comment

## `likes`

## `friends`

## `friend_requests`