### Spots
  * Creates a new spot with a modal
    * `POST /api/spots`
  * Get a list of all spots
    * `GET /api/spots`
  * See information on a single spot
    * `GET /api/spots/:spotId`
  * Edit a spot in profile page with a modal
    * `PUT /api/spots/:spotId`
  * Delete a spot in profile page with a modal
    * `DELETE /api/spots/:spotId`

### Reviews
  * Create a new review with a modal
    * `POST /api/reviews`
  * Reviews can be seen on the single spot page
  * Edit a posted review
    * `PUT /api/reviews/:reviewId`
  * Delete a posted review
    * `DELETE /api/reviews/:reviewId`


## COMING SOON

### Bookings
  * Creates new booking
    * `POST /api/bookings`
  * Get a list of bookings if user owns spot
    * `GET /api/bookings/:spotId`
  * Delete a booking
    * `DELETE /api/bookings/:bookingId`


### Messaging
  * Send a message to spot owner
    * `POST /api/:spotId`
  * See all sent message and recieved messages
    * `GET /api/:userId/messages`
  * Delete old messages
    * `DELETE /api/:messageId`


### Search Bar
  * Search Bar will search by city or state