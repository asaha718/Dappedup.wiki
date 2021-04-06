## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` -returns the user's information of posts and experience
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - retrieves a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `comments`
* `GET /api/comments` - returns a comment
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment

### `jobs`
* `GET /api/jobs` -returns multiple jobs associated with a company
* `GET /api/jobs/:id` - returns job post and associated information. Includes apply button to form. 

### `companies`
* `GET /api/companies/:id` - returns company page.

