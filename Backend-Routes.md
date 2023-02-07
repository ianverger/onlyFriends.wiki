## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - index: all users
+ `GET /api/users/:id` - show user profile
+ `POST /api/users` - create user
+ `PATCH /api/users/:id` edit user

### `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

### `posts`
+ `GET /api/posts/` - index: all posts
+ `GET /api/posts/:id` - show post
+ `POST /api/posts` - create post
+ `PATCH /api/posts/:id` - edit post
+ `DELETE /api/posts/:id` - delete post

### `comments`
+ `POST /api/comments` - create comment
+ `DELETE /api/comments/:id` - delete comment

### `likes`
+ `POST /api/likes` - create like
+ `DELETE /api/likes/:id` - delete like

### `friends`
+ `GET /api/friends` - all friends
+ `POST /api/friends` - add friend
+ `PATCH /api/friends/:id` - accept/deny request
COMING SOON: + `DELETE /api/friends/:id` - unfriend 