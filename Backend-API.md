This is a list of backend API routes and methods used to create, update, and delete user's accounts, pairings, and reviews.

***
## Landing/Splash
* DISPLAY: `GET /`

## User Profile
* DISPLAY: `GET /:user_id`
    * Previous Pairings will also be displayed on Profile.
* UPDATE: `PUT /:user_id/edit`
* REMOVE: `DELETE /:user_id/delete`

## New Pairing
* DISPLAY FORM: `GET /pair/:user_id/`
    * Result will be displayed on `/pair` in place of form.
* SUBMIT FORM: `POST /pair/new/:user_id/:pizza_place`
    * Will make a call to TMDb API

## Previous Pairings
* DISPLAY: `GET /:user_id/`
* REMOVE: `DELETE /:user_id/delete/:pairing_id`

## Review Pairings
* VOTE: `PATCH /:user_id/:pairing_id`
