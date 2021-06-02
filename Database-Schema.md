![Image of DB Schema](./images/schema.png)

## `users`

| **Column Name**   | **Data Type** | **Details**                   |
| ----------------- | ------------- | ----------------------------- |
| `id`              | integer       | serial, not null, primary key |
| `email`           | string        | not null, unique              |
| `hashed_password` | string.binary | not null                      |
| `first_name`      | string        | not null                      |
| `last_name`       | string        | not null                      |
| `picture_url`     | string        |                               |

- A `user` **has many** `moods`
- A `user` **has many** `goals`
- A `user` **has many** `habits`
- A `user` **has many** `observations`

## `moods`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `date`          | date          | not null                      |
| `rating`        | integer       | not null                      |
| `user_id`       | integer       | not null, foreign key         |

- A `mood` **belongs to** a `user`
- FOREIGN KEY `user_id` REFERENCES `users(id)`

## `goals`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `created_at`    | date          | not null                      |
| `completed_at`  | date          |                               |
| `title`         | string        | not null                      |
| `user_id`       | integer       | not null, foreign key         |

- A `goal` **belongs to** a `user`
- A `goal` **has many** `steps`
- FOREIGN KEY `user_id` REFERENCES `users(id)`

## `steps`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `body`          | string        | not null                      |
| `completed`     | boolean       | not null                      |
| `goal_id`       | integer       | not null, foreign key         |

- A `step` **belongs to** a `goal`
- FOREIGN KEY `goal_id` REFERENCES `goals(id)`

## `habits`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `title`         | string        | not null                      |
| `user_id`       | integer       | not null, foreign key         |

- A `habit` **belongs to** a `user`
- A `habit` **has many** habit_completions
- FOREIGN KEY `user_id` REFERENCES `users(id)`

## `habit_completions`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `completed`     | boolean       | not null                      |
| `date`          | date          | not null                      |
| `habit_id`      | integer       | not null, foreign key         |

- A `habit_completion` **belongs to** a `habit`
- FOREIGN KEY `habit_id` REFERENCES `habits(id)`

## `observations`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `picture_url`   | string        | not null                      |
| `title`         | boolean       | not null                      |
| `body`          | string        | not null                      |
| `user_id`       | integer       | not null, foreign key         |

- A `habit` **belongs to** a `user`
- FOREIGN KEY `user_id` REFERENCES `users(id)`
