## Database Schema Design

![AirBnB Database Schema](airbnb-database-schema.png)
Link: https://dbdiagram.io/d/640187cc296d97641d851f6b

## Users

* Returns the information about the current user that is logged in.
  * `GET /api/session`
* Logs in a current user with valid credentials and returns the current user's
information.
  * `POST /api/session`
* Creates a new user, logs them in as the current user, and returns the current
user's information.
  * `POST /api/users`
 
## Spots

* Returns all the spots.
  * `GET /api/spots`
* Returns all the spots owned (created) by the current user.
  * `GET /api/spots/current`
* Returns the details of a spot specified by its id.
  * `GET /api/spots/:spotId`
* Creates and returns a new spot.
  * `POST /api/spots`
* Create and return a new image for a spot specified by id.
  * `POST /api/spots/:spotId/images`
* Updates and returns an existing spot.
  * `PUT /api/spots/:spotId`
* Deletes an existing spot.
  * `DELETE /api/spots/:spotId`

## Reviews

* Returns all the reviews written by the current user.
  * `GET /api/reviews/current`
* Returns all the reviews that belong to a spot specified by id.
  * `GET /api/spots/:spotId/reviews`
* Create and return a new review for a spot specified by id.
  * `POST /api/spots/:spotId/reviews`
* Create and return a new image for a review specified by id.
  * `POST /api/reviews/:reviewId/images`
* Update and return an existing review.
  * `PUT /api/reviews/:reviewId`
* Delete an existing review.
  * `DELETE /api/reviews/:reviewId`

## Bookings

* Return all the bookings that the current user has made.
  * `GET /api/bookings/current`
* Return all the bookings for a spot specified by id.
  * `GET /api/spots/:spotId/bookings`
* Create and return a new booking from a spot specified by id.
  * `POST /api/spots/:spotId/bookings`
* Update and return an existing booking.
  * `PUT /api/bookings/:bookingId`
* Delete an existing booking.
  * `DELETE /api/bookings/:bookingId`
 
## Images

* Delete an existing image for a Spot.
  * `DELETE /api/spot-images/:imageId`
* Delete an existing image for a Review.
  * `DELETE /api/review-images/:imageId`

