# ## Backend Routes

## HTML

GET / StaticPagesController#root

## API Endpoints

### session
* POST /api/session - log in
* DELETE /api/session - log out

### songs
* GET /api/albums/:album_id/songs/:id - returns a song
* POST /api/playlists/:playlist_id/songs - create song in playlist
* DELETE /api/playlists/:playlist_id/songs/:song_id - removes song from playlist

### albums
* GET /api/albums - returns relevant albums (filtered by data/params)
* GET /api/albums/:id - returns an album

### playlists
* GET /api/playlists - returns relevant playlists (filtered by data/params)
* GET /api/playlists/:id - returns playlists
* POST /api/playlists - creates a new playlist
* DELETE /api/playlists - deletes a new playlist

### users

* GET /api/users - returns the user information of displayed album and for the User Search feature
* POST /api/users - sign up
* PATCH /api/users/:user_id - update user account
* DELETE /api/users/:user_id - remove user account

### follows
* POST /api/playlists/:playlist_id/follow - subscribe to a playlist
* DELETE /api/playlists/:playlist_id/follow - unsubscribe to a playlist

### friends
* POST /api/users/:user_id/friend - add a friend
* DELETE /api/users/:user_id/friend - remove a friend