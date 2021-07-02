# Frontend Routes and Components
## Organization for Frontend Components:
* Root
  * App
    * Navbar - Search if user logged in
    * Main Component
    * Sidebar


***

# Main Components

** If not logged in
* `/` - Login and Signup, user redirects here if not logged in
  * Splash
  * LoginForm
  * SignUp
Form
** If logged in

* `/feed` - home feed page that shows posts from all users user is friends with, as well as comments
  * `PostForm` - For creating a new post (Will make this a modal)
  * `PostFeed` - feed of posts
    * `PostFeedItem`
      * `CommentIndex`
        * `CommentItem`
        * `CommentForm` - Modal

* `/users/id` - profile page for specified `userId`
  * `ProfileHeader`
  * `ProfileInfo`
   