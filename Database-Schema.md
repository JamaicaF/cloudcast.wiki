# Database Schema
## `users`

|   Column name   |   Data type  |  Details             |
| --------------- | ------------ |--------------------- |
| `id`              | integer      |not null, primary key |
| `username`        | string       |not null, indexed, unique |
| `email`           | string       |not null, indexed, unique |
| `password_digest` | string       |not null    |
| `session_token`   | string       |not null, indexed, unique |
| `profile_img_url` | string       |
| `cover_img_url`   | string       |
| `bio`             | text         |
| `country`         | string       |
| `city`            | string       |
| `created_at`      | datetime     |not null    |
| `updated_at`      | datetime     |not null    |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* user may submit optional profile and/or cover images
* user may submit optional biographical and location information
* user has many `cloudcasts`

## `cloudcasts`
|   Column name   |   Data type  |  Details             |
| --------------- | ------------ |--------------------- |
| `id`              | integer      |not null, primary key |
| `title`           | string       |not null      |
| `user_id`         | integer      |not null, foreign key, indexed   | 
| `audio_url`        | string       |not null      |
| `audio_length`     | string       |not null      |
| `show_img_url`    | string       |
| `description`     | text         |
| `genre_tag`       | string       |
| `created_at`      | datetime     |not null  |
| `updated_at`      | datetime     |not null  |
* index on `user_id`
* `user_id` references `users`
* user may submit optional show image, description, and/or genre tag
