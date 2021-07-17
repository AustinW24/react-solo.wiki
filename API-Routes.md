# API Endpoints
The API routes features listed below will dynamically update the page to mimic features similar to that of a single page application where certain components will update in the background and re-render without refreshing the whole page. This will create a seamless and smooth feel for the user for certain features.

## Likes
* A user who is logged in can like a song or unlike a song and get a quick visible update to receive a visible confirmation on their UI without causing a refresh/redirect of the whole page
  * The following are the endpoints that will be attributed to this feature:
    * `POST /api/post/:id/likes`
    * `DELETE /api/post/:id/likes`

## Comments
* A user who is logged in can delete one of their own comments under post, removing it from the list of visible comments without causing a refresh/redirect.
  * The following are the endpoints that will be attributed to this feature:
    * `DELETE /api/comments/:id`

## Follows
* A user who is logged in can follow or unfollow a user and get a quick visible update to receive a visible confirmation on their UI without causing a refresh/redirect of the whole page
  * The following are the endpoints that will be attributed to this feature:
    * `POST /api/user/:id/follow`
    * `DELETE /api/user/:id/follow`

