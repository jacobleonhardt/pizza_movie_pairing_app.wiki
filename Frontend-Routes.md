This is a list of frontend routes used to navigate pieflix. These links will be found in the navigation bar.

***

## LANDING/SPLASH and ENTRENCE/EXIT POINTS
* LANDING: `/`
* CREATE: `/create`
    * Redirects to `/:id` upon successful account creation.
* LOGIN: `/login`
    * Redirects to `/:id` upon successful login.
* LOGOUT: `/logout`
    * Redirects to `/login` upon successful logout.

## INTERIOR PAGES
* PROFILE: `/:id`
* PREVIOUS PAIRINGS: `/:id`
* EDIT PROFILE: `/:id/edit`
    * Redirects to `/:id` upon successful update.
* DELETE PROFILE: `/:id/edit`
    * Redirects to `/create` upon successful deletion.
* NEW PAIRING: `/:id/new`


