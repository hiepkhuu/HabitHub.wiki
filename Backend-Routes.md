# API Endpoints
### `Session`
* `POST /api/session` => login
* `DELETE /api/session` => log out
### `Users`
* `POST /api/users` => sign up
* `GET /api/users` => returns list of users
* `GET /api/users/:id` => returns specific user
* `PATCH /api/users/:id` => update user
### tasks
* `POST /api/habits` => add a habit
* `GET /api/habits/:id` => returns a specific habit
* `PATCH /api/habits/:id` => update a specific habit
* `DELETE /api/habits/:id` => delete a specific habit
* `GET /api/habits/users/:id` => returns a list of habits for a specific user
### Rewards
* `POST /api/achievements` => add an achievement
* `GET /api/achievements/:id` => returns a specific achievement
* `PATCH /api/achievements/:id` => update a specific achievement
* `DELETE /api/achievements/:id` => delete a specific achievement
* `GET /api/achievements/users/:id` => returns a list of achievements for a specific user

