# Backend Routes
profile friends, comments

### `users`
- `GET /api/users` - return all users
- `GET /api/users/:id` - return a specific user
- `POST /api/users` - create a new user
- `PATCH /api/users/:id` - edit a specific user 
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
- `GET /api/likes` - return all likes
- `GET /api/likes/:id` - returns a specific like
- `POST /api/likes` - create a new like
- `DELETE /api/likes/:id` - destroy a specific like

### `friend_requests`
- `GET /api/friend_requests` - return all friend requests (if `connected`=true, the request was approved)
- `GET /api/friend_requests/connected` - return all approved friend requests (aka all friends)
- `POST /api/friends` - create a friend request
- `DELETE /api/friends/:id` - delete/revoke friend_request


### `profile_pics`
- `GET /api/users/:id/profile_pics` - return user's profile_pic url
- `POST /api/users/:id/profile_pics` - create a new profile_pic
- `PATCH /api/users/:id/profile_pics/:pic_id` - edit profile_pic
- `DELETE /api/users/:id/profile_pics/:pic_id` - destroy a profile_pic

### `work`
- `GET /api/users/:id/work` - return user's work
- `POST /api/users/:id/work` - create a new work
- `PATCH /api/users/:id/work/:work_id` - edit work
- `DELETE /api/users/:id/work/:work_id` - destroy work entry

### `school`
- `GET /api/users/:id/school` - return user's school
- `POST /api/users/:id/school` - create a new school
- `PATCH /api/users/:id/school/:school_id` - edit school
- `DELETE /api/users/:id/school/:school_id` - destroy school entry

### `relationship`
- `GET /api/users/:id/relationship` - return user's relationship
- `POST /api/users/:id/relationship` - create a new relationship
- `PATCH /api/users/:id/relationship/:relationship_id` - edit relationship
- `DELETE /api/users/:id/relationship/:relationship_id` - destroy relationship entry

### `bio`
- `GET /api/users/:id/bio` - return user's bio
- `POST /api/users/:id/bio` - create a new bio
- `PATCH /api/users/:id/bio/:bio_id` - edit bio
- `DELETE /api/users/:id/bio/:bio_id` - destroy bio entry

### `birthday`
- `GET /api/users/:id/birthday` - return user's birthday
- `POST /api/users/:id/birthday` - create a new birthday
- `PATCH /api/users/:id/birthday/:birthday_id` - edit birthday
- `DELETE /api/users/:id/birthday/:birthday_id` - destroy birthday 
