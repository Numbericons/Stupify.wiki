My components are organized as follows:

* Root
   * App
     *  NavBar
        * (main component goes here)
        * Player
        * Footer
 
The following routes, defined in App, will render components 
between NavBar and Footer.

* `/`
  * `Splash Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/playlists`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/playlists/new`
  * `PlaylistForm`
* `/playlists/:playlistId`
  * `PlaylistShow`
* `/playlists/:playlistId/edit`
  * `PlaylistForm`
* `/albums`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/albums/:albumId`
  * `AlbumShow`
* `/users/:userId`
  * `ProfileComponent`
  * `Follow Users`