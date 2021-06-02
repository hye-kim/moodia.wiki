### `Users`

- `GET` `api/users/` - returns all users
- `POST` `api/users` - creates a new user
- `GET` `api/users/:userId` - returns specific user's information
- `PUT` `api/users/:userId` - edits a specific user's information

### `Session`

- `POST` `api/session` - logs in a user
- `DELETE` `api/session` - logs out a user

### `Moods`

- `GET` `api/moods/` - returns a user's moods
- `POST` `api/moods/` - creates a mood rating for a particular day
- `PUT` `api/moods/:moodId` - edits a user's mood rating for a particular day
- `DELETE` `api/moods/:moodId` - deletes a user's mood rating for a particular day

### `Goals`

- `GET` `api/goals/` - returns a user's goals
- `POST` `api/goals/` - creates a goal
- `PUT` `api/goals/:goalId` - edits a goal
- `DELETE` `api/goals/:goalId` - deletes a goal

- `GET` `api/goals/:goalId/steps` - returns a goal's information
- `POST` `api/goals/:goalId/steps` - creates a step for a goal
- `PUT` `api/goals/:goalId/steps/:stepId` - edits a step for a goal
- `DELETE` `api/goals/:goalId/:stepId` - deletes a step for a goal

### `Habits`

- `GET` `api/habits/` - returns a user's habits
- `POST` `api/habits/` - creates a habit
- `PUT` `api/habits/` - edits a habit
- `DELETE` `api/habits/` - deletes a habit

- `GET` `api/habits/:habitId/completions` - returns a habit's information
- `POST` `api/habits/:habitId/completions` - creates a habit completion
- `PUT` `api/habits/:habitId/completions/:completionId` - edits a habit completion

### `Observations`

- `GET` `api/observations/` - returns a user's observations
- `POST` `api/observations/` - creates an observation
- `PUT` `api/observations/:id` - edits an observation
- `DELETE` `api/observations/:id` - deletes an observation
