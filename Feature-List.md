# Features MVP

## Hosting on Heroku
* Our application will be able to be deployed and will be serviceable through Heroku.

## Sign up / Login / User Authentication 
* Our application's users will be able to sign up with a username and password.
* Usernames will be unique, meaning no one else can have the same username (validations are set in place to ensure this).
* Users will login using their username and password through an authentication service.

## Authorization
* Features that are only available once the user logs in:
  * Editing their profile/playlist.
  * Make, update and delete their own song/album.
  * Like a song/album.
  * Comment on song/album.
  * View stream.
  * Follow a user.
* DEMO user
  * This feature to allow a new user to test the website functionality without having to sign up.
  * The demo user will have limited authorization to certain features.

*uploads === song/album

## Songs
* Logged in users
  * Can create a song upload, edit the title of a song, and delete a song.
* Users that are not logged in
  * Can view songs/albums and view users profile pages.
* All users can
  * View other users uploads.
  * View global uploads.

## Progress Bar
* as any type of user 
 * you are able to be redirected to another page and not have it affect the functionality
of the progress bar(song keeps continuing)
 * see the duration of the current playing song.
 * be able to play a song/album

## Comments 
* Logged in users
  * Can create, read, and delete comments.
* All users can
  * View a uploads comments/likes.
 
## Likes 
* For liking a song/album, logged in users can do the following
  * Create a like on a upload.
  * Unlike a upload (delete).
* All users can view likes on a upload.

## Following a user
* Logged in users can follow another user.
* Add relationship to user through joins table (many to many).

## User feed (home page)
* When logged in, user will be able to see:
  * All uploads for people you follow (follow tab).
  * All uploads (main global feed tab).


## README
* Brief explanation of what the app is and does.
* How to start development environment.
* Technologies used.
* Link to live site.
* Link to Wiki docs.
* Discussion of two features that show off the team's technical abilities.
* Discussion of both challenges faced and the way the team solved them.
* Code snippets to highlight the best code.

## Bonus
* Display/edit profile
  * Logged users have the ability to make small changes(add social links, about me, etc.).
* Change visibility of post
  * Logged in users can who are allowed to see their posts (followers, public, private).
* Create a playlist
  * Logged in users can create a playlist that holds all the songs they've liked.