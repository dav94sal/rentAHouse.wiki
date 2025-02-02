** All pages contain a navigation bar with login/signup or logout buttons.

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays all spots.

### Home page

* `GET /spots`

## `/spots/:spotId`

This page displays a single spot in detail.

### Spot Details page

* `GET /spots/:spotId`
* `GET /spots/:spotId/reviews`
* 'DELETE /reviews/:reviewId'

## `/spots/:spotId/new`

This page displays a form to create a new spot.

### New Spot page

* `POST /spots`

## `/spots/:spotId/edit`

This page displays a form to edit an existing spot.

### Edit Spot

* `PUT /spots/:spotId`

## `/spots/:spotId/current`

This page displays a logged in users spots with options to create, edit, and delete.

### Manage Spots page

* 'GET /spots/current'
* 'GET /spots/:spotId/bookings'
* 'PUT /spots/:spotId'
* 'DELETE /spots/:spotId'
* 'DELETE /spot-images/:imageId'
* 'DELETE /spot-reviews/:imageId'
