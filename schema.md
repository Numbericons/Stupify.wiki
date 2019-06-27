# Database Schema


## `songs`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed         |
| `album_id`        | integer   | not null, indexed, foreign key |
| `song_url`        | string    | not null, unique          |
| `track_num`       | integer   | not null                  |         
| `duration`        | integer   | not null                  |
| `plays`           | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ album_id references albums
+ index on `title`
+ index on `album_id`

## `albums`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `artist_id`       | integer   | not null, indexed, foreign key |
| `year`            | integer   | not null                  |
| `album_art_url`     | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ artist_id references artists
+ index on `name`
+ index on `artist_id`
+ index on [:name, :artist_id], unique: true

## `artists`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `mon_listeners`   | integer   | not null                  |
| `image_url`       | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `name`

## `playlists`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `name`            | string    | not null, indexed         |         
| `description`     | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ owner_id references users
+ index on `name`
+ index on `owner_id`
+ index on [:owner_id, :name], unique: true

## `songlist`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `song_id`         | integer   | not null, indexed, foreign key |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ song_id references users
+ playlist_id references playlists
+ index on `song_id`
+ index on `playlist_id`

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `follows`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, foreign key |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ user_id references users
+ playlist_id references playlists
+ index on [:user_id, :playlist_id], unique: true

## `friends`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `friend_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ owner_id references users
+ friend_id references users
+ index on [:owner_id, :friend_id], unique: true