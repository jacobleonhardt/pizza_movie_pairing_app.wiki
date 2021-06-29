This is a list of backend API routes and methods used to create, update, and delete user's accounts, pairings, and reviews.

***
## Landing/Splash
* DISPLAY: `GET /`

## User Profile
* DISPLAY: `GET /:id`
* UPDATE: `PUT /:id/edit`
* REMOVE: `DELETE /:id/delete`

## New Pairing
* DISPLAY FORM: `GET /:id/new`
* SUBMIT FORM: `POST /:id/new`
    * Will make a call to TMDb API
    * Result will be displayed on `/:id/new` in place of form.

## Previous Pairings
* DISPLAY: `GET /:id/previous`
* REMOVE: `DELETE /:id/previous/delete`

## Review Pairings
* DISPLAY: `GET /:id/previous`
* VOTE: `PATCH /:id/previous`
