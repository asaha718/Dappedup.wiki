## `users`
| **Column Name**   | **Data Type** | **Details**                 |
|-------------------|---------------|-----------------------------|
| `id`              | integer       | not null, primary key       |
| `email`           | string        | not null, unique, indexed   |
| `password_digest` | string        | not null                    |
| `session_token`   | string        | not null, unique, indexed   |
| `full_name`       | string        | not null                    |
| `bio`             | text          | not null                    |
| `location`        | string        | not null                    |
| `job title`       | string        | not null                    |
| `created_at`      | datetime      | not null                    |
| `updated_at`      | datetime      | not null                    |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | text          | not null                       |
| `author_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on `author_id, unique: true`
* `author_id` references `users`

## `comments`

| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | text          | not null                       |
| `author_id`     | integer       | not null, indexed, foreign key |
| `post_id`       | integer       | not null, foreign key          |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on `author_id`
* `post_id` references `posts`

## `connections`

| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `requester_id`  | integer       | not null, indexed, foreign key |
| `requestee_id`  | integer       | not null, indexed, foreign key |
| `status`        | boolean       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on `requester_id and requestee_id`
* `requester_id and requestee_id` references `users`

## `companies`

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed, unique     |
| `industry`      | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* index on `name, unique: true`

## `jobs`

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null, indexed     |
| `description`   | text          | not null              |
| `location`      | string        | not null              |
| `hiring_status` | boolean       | not null              |
| `company_id`    | integer       | not null, foreign key |
| `applicant_id`  | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* index on `title`
* `company_id` references `companies`
* `applicant_id` references `users`

