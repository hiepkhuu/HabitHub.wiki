# API Endpoints
### `Session`
* `POST /api/session` => login
* `DELETE /api/session` => log out

### `Users`
* `POST /api/users` => sign up
* `GET /api/users` => returns users list
* `GET /api/users/:id` => returns single user
* `PATCH /api/users/:id` => update user

### tasks
* `POST /api/habits` => add a task
* `GET /api/habits/:id` => returns one task
* `PATCH /api/habits/:id` => updates one task
* `DELETE /api/habits/:id` => deletes one task
* `GET /api/habits/users/:id` => returns a list of task for the user

### Rewards
* `POST /api/achievements` => add an reward
* `GET /api/achievements/:id` => returns a specific award
* `PATCH /api/achievements/:id` => update a specific award
* `DELETE /api/achievements/:id` => delete a specific award
* `GET /api/achievements/users/:id` => returns a list of rewards for the user

