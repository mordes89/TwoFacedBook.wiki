# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/posts/:post_id/users` returns list of users that liked a particular post
- `GET /api/replies/:reply_id/users` returns list of users that liked a particular reply
- `GET /api/users/:id` - returns details of a single user, their posts
- `POST /api/users` - sign up a new user, returns current user information (the new user)
- `PATCH /api/users/:id` - edit a user (only when id is current user)
- `GET /api/users/search` - custom route, used with a query string, returns users matching a search for the search suggestions and people tab of the search results

### `session`
- `POST /api/session` - log in - returns current user information
- `DELETE api/session` - log out

### `posts`
- `GET /api/posts` - returns recent posts from users the current user follows
- `GET /api/posts/:id` - returns the information for a single post. Including its replies and some user information for the post and each reply
- `POST /api/posts` - creates a new post, returns that new post's information
- `PATCH /api/posts/:id` - edits a particular post, returns that post's new information
- `DELETE /api/posts/:id` - deletes a post
- `GET /api/posts/search` - custom route, used with query string - searches contents of post for search string and returns matching posts with some user information

### `replies`
- `GET /api/users/:user_id/replies` - returns a user's replies to populate the 'posts & replies' tab of the user profile page
- `GET /api/replies/:id` - returns information for a particular reply, its parent post, and its replies as well as some user information for each
- `POST /api/posts/:post_id/replies` - creates a new reply for a post, returns information about the new reply and parent post
- `PATCH /api/replies/:id` - edits a particular reply and returns the reply's new information
- `DELETE /api/replies/:id` - deletes a reply

Note: We don't need route for `GET /api/posts/:post_id/replies` as that information will be returned as part of the `GET /api/posts/:id` request

### `likes`
- `GET /api/users/:user_id/likes` - returns post information and some user information of the liked posts for the 'likes' tab of the user profile page
- `POST /api/posts/:post_id/likes` - Like a post
- `POST /api/replies/:reply_id/likes` - Like a reply
- `DELETE /api/likes/:id` - Unlike a post or reply (deletes the like)

### `follows`
- `POST /api/users/:user_id/follows` - follow a user
- `DELETE /api/follow/:id` - unfollow a user