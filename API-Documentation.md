### Spots
  * Creates a new spot with a modal
    * `POST /api/spots`
  * Get a list of all spots
    * `GET /api/spots`
  * Edit a spot in profile page with a modal
    * `PUT /api/:spotId`
  * Delete a spot in profile page with a modal
    * `DELETE /api/:spotId`

### Bookings
  * Creates new booking
    * `POST /api/bookings`
  * Get a list of bookings if user owns spot
    * `GET /api/:spotId/bookings`
  * Delete a booking
    * `DELETE /api/:bookingId`

### Reviews
  * Create a new review with a modal
    * `POST /api/reviews`
  * See all reviews on a spot
    * `GET /api/:spotId`
  * Edit a posted review
    * `PUT /api/:reviewId`
  * Delete a posted review
    * `DELETE /api/:reviewId`

### Messaging
  * Send a message to spot owner
    * `POST /api/:spotId`
  * See all sent message and recieved messages
    * `GET /api/:userId/messages`
  * Delete old messages
    * `DELETE /api/:messageId`


### Search Bar
  * Search Bar will search by city or state