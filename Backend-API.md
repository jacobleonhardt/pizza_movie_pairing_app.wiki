This is a list of backend API routes and methods used to create, update, and delete user's accounts, pairings, and reviews.

***
## Landing/Splash
* DISPLAY: `GET /`

## User Profile
* DISPLAY: `GET /`
    * Previous Pairings will also be displayed on Profile.
* UPDATE: `PUT or PATCH /auth/update/:user_id`
* REMOVE: `DELETE /auth/delete/:user_id`

## New Pairing
* DISPLAY FORM: `GET /pair/`
    * Result will be displayed on `/pair` in place of form.
* SUBMIT FIND A FILM FORM: `GET /pair/new/:user_id/:pizza_place`
    * Will make a call to TMDb API
* SUBMIT PICK A PIZZA FORM: `GET /pair/new/:user_id/:movie_title/:movie_release_year`
    * Will make a call to TMDb API

## Previous Pairings
* DISPLAY: `GET /:user_id/`
* REMOVE: `DELETE /delete/:pairing_id`

## Review Pairings
* VOTE: `GET /:user_id/:vote/:user_id/:pairing_id`
