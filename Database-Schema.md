### `users`

| `column_name`   | `data_type`     | `details` |
| ------------- |:-------------:| :-------|
| id | integer | not null, primary key |
| email | string | not null, unique|
| password digest | string | not null |
| session token | string | not null, unique |
| created at | datetime | not null |
| updated at | datetime | not null |

* index on email, unique: true
* index on session_token, unique: true


### `movies_shows`

| `column_name`   | `data_type`     | `details` |
| ------------- |:-------------:| :-------|
| id | integer | not null, primary key |
| title | string | not null|
| description | text | not null|
| genre_id | integer | not null|
| year | integer | not null |
| video type | string | not null |
| rating | string | not null |
| created at | datetime | not null |
| updated at | datetime | not null |

* index on title
* index on genre_id which is a foreign key to our genre table

### `genres`

| `column_name`   | `data_type`     | `details` |
| ------------- |:-------------:| :-------|
| id | integer | not null, primary key |
| genre | string | not null, unique|
| created at | datetime | not null |
| updated at | datetime | not null |

### `movie_genre` 

| `column_name`   | `data_type`     | `details` |
| ------------- |:-------------:| :-------|
| id | integer | not null, primary key |
| genre id | integer | not null, unique|
| movie id | integer | not null|
| created at | datetime | not null |
| updated at | datetime | not null |

* joins table for movies/shows and genres
* index on genre id foreign key to genre table
* index on movie/show id foreign key to movies/shows table

### `users_list`

| `column_name`   | `data_type`     | `details` |
| ------------- |:-------------:| :-------|
| id | integer | not null, primary key |
| user id | integer | not null, unique|
| movie id | integer | not null|
| created at | datetime | not null |
| updated at | datetime | not null |

* index on user_id foreign key to user table
* index on video_id, unique: true foreign key to movies/shows table


