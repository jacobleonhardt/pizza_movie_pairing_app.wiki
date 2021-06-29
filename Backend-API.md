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
* DISPLAY FORM: `GET /:user_id/new`
    * Result will be displayed on `/:user_id/new` in place of form.
* SUBMIT FORM: `POST /:user_id/new`
    * Will make a call to TMDb API

## Previous Pairings
* DISPLAY: `GET /:user_id/`
* REMOVE: `DELETE /:user_id/delete/:pairing_id`

## Review Pairings
* VOTE: `PATCH /:user_id/:pairing_id`
