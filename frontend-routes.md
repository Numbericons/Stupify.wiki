My components are organized as follows:

* Root
   * App
     *  NavBar
        * (main component goes here)
        * Footer
 
The following routes, defined in App, will render components 
between NavBar and Footer. 

/playlists/:playlistid
/album/:albumid

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /home
  * ChirpIndex
    * ChirpIndexItem
* /users/:userId
  * ProfileComponent
  * ChirpIndex
    * ChirpIndexItem
* /chirps/new
  * ChirpForm
* /chirps/:chirpId
  * ChirpShow
* /chirps/:chirpId/edit
  * ChirpForm
