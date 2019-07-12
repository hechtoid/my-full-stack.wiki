### component hierarchy:

* Root
  * App
    * Nav
    * #content

### hash routes: 

* /       
   * home      
   `signed_in?`
  * purchases
  * follows
* /signin
  * newSess
* /signup
  * newUser
* /albums
  * oneAlbum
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

