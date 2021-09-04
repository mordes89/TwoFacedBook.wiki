# Backend Routes
profile friends, comments

## HTML
- `GET /` `StaticPagesController#root`

### `users`
- `GET /api/users` - return all users
- `GET /api/users/:id` - return a specific user
- `POST /api/users` - create a new user
- `PATCH /api/users/:id` - edit a specific user's info
- `DELETE /api/users/:id` - destroy! a user

### `session`
- `POST /api/session` - log in - (sessions#create)
- `DELETE api/session` - log out (sessions#destroy)

### `posts`
- `GET /api/posts` - return all posts
- `GET /api/posts/:id` - returns a specific post
- `POST /api/posts` - create a new post
- `PATCH /api/posts/:id` - edit a specific post
- `DELETE /api/posts/:id` - destroy a specific post

### `replies`
- `GET /api/replies` - return all replies
- `GET /api/replies/:id` - returns a specific reply
- `POST /api/replies` - create a new reply
- `PATCH /api/replies/:id` - edit a specific reply
- `DELETE /api/replies/:id` - destroy a specific reply

### `likes`
- `GET /api/likes/:id` - returns a specific like
- `POST /api/likes` - create a new like
- `DELETE /api/likes/:id` - destroy a specific like

### `friend_requests`
- `GET /api/friend_requests` - return all friend requests (if `connected`=true, the request was approved)
- `GET /api/friend_requests/connected` - return all approved friend requests (aka all friends)
- `POST /api/friends` - create a friend request
- `DELETE /api/friends/:id` - delete/revoke friend_request
