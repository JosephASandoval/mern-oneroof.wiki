# API Endpoints
### `users`
* `GET /api/users/:id` - User Show Page
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
### `posts`
* `GET /api/posts` - returns all posts
* `POST /api/posts` - create new post
* `GET /api/posts/:id` - returns specific post
* `PATCH /api/posts/:id` - edit post
* `DELETE /api/posts/:id` - delete post
### `expenses` 
* `GET /api/expenses` - display all expenses for household
* `POST /api/expenses` - create new expense
* `GET /api/expenses/:id` - display specific expense
* `PATCH /api/expenses/:id` - check off expense as paid
* `DELETE /api/expenses/:id` - delete expenses
### `todos`
* `GET /api/todos` - return all todos
* `POST /api/todos` - create new todo
* `GET /api/todos/:id` - display specific todo
* `PATCH /api/todos/:id` - check off expense as paid
* `DELETE /api/todos/:id` - delete todos