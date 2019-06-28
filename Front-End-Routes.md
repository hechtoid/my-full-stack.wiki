### component hierarchy:

* Root
  * App
    * Nav
    * #content

### hash routes: 

* /       
   * home      
   `logged_in?`
  * purchases
  * follows
* /signin
  * newSess
* /signup
  * newUser
* /artists
  * artistIndex
* /artists/:artistId
  * artistShow
    * songIndex
* /songs/:songId
  * songPlayer
  * songInfo
* /songs/new
  * songUpload
* /search/:queryString
  * songIndex

