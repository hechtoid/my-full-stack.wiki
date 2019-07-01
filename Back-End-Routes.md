## html
* `GET /` static root

## api
### users
* `POST /api/users` sign up
* `GET /api/users/:id` user's follows and purchases
### session
* `POST /api/session` sign in
* `DELETE /api/session` sign out
### artists
* `GET /api/artists` artists' index
* `GET /api/artists/:id` artist's page
### songs
* `GET /api/songs/:id` song page
* `POST /api/songs
### search
* `GET /api/search/:pattern` match artist or song by pattern
