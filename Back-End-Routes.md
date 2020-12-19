# Backend Routes

## HTML
 * `GET /StaticPagesController #root`

## API Endpoints
## `users`
 * `GET  /api/users` - shows a whole list of users
 * `SHOW /api/users/:id` - returns information about their reputation and descriptions 
 * `POST /api/users` - sign up
 * `PATCH /api/users/:id` - updates an user's credentials

## `session`
 * `POST /api/session` - login
 * `DELETE /api/session` - logout

## `goals`
 * `GET /api/goals` - returns index of goals from user
 * `POST /api/goals` - creates a goal
 * `PATCH /api/goals/:id` - updates a goal based on id
 * `DELETE /api/goals/:id` - deletes a goal

## `comments`
 * `GET /api/comments/:goalId` - returns comments for particular goal
 * `POST /api/comments/:goalId` - creates a comment for particular goal
 * `PATCH /api/comments/:goalId/:id` - updates a comment
 * `DELETE /api/comments/:goalId/:id` - deletes an comment