# User-facing routes

## `/login`
 ### **Log in page**
 This page displays a log in form.
 * `GET /login`
 * `POST /login`

## `/sign-up`
 ### **Sign up page**
 This page displays a sign-up form.
 * `GET /sign-up`
 * `POST /sign-up`

## `/following/feed`
 ### **Home page**
 This page displays the user's feed which includes posts from people they follow.
 * `GET /feed`
 * `POST /feed`

## `/all/feed`
 ### **Home page**
 This page displays the user feed which includes posts/playlists from everyone on the site.
 * `GET /feed`
 * `POST /feed`


## `/my-profile`
 ### **User profile page**
 This page displays the user's profile.
 * `GET /my-profile`
 * `POST /my-profile`

## `/user/:id`
 ### **User profile page**
 This page displays the users profile page that matches the id.
 * `GET /user/:id`
 * `POST /user/:id`

## `/posts/:id`
 ### **Specific post page**
 This page will only Show a specific post that matches the id.
 * `GET /posts/:id`
 * `POST /posts/:id`
 * `DELETE /posts/:id`
 * `PATCH /posts/:id`
 * `PUT /posts/:id`
## `posts/:id/comments`

 ### **Sets Playlists**
 This page will show all playlists/sets the user has created.
 * `GET /user/sets/:id/`
 * `POSTS /user/sets/:id`
 * `DELETE /user/sets/:id`
 * `PATCH /user/sets/:id`
 * `PUT /user/sets/:id`