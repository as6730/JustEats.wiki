### HTML Routes
* `GET /StaticPagesController#root`

### Frontend Routes

* `/` root (homepage)
* `/signup` 
* `/signin`
* `/search` - search results (for restaurants)
* `/restaurant/:restaurantId` - shows a specific restaurant
* `/restaurant/:restaurantId/review/:reviewId` - shows a specific review for a specific restaurant

### API Endpoints

`user`
* `POST /api/user` - sign in the user
* `POST /api/user` - sign up the user
* `GET /api/user/:id` - returns the user's information
* `PATCH /api/user/:id` - update the user's information

`restaurants`
* `POST /api/restaurants` - create a specific restaurant
* `DELETE /api/restaurants/:id` - deletes a specific restaurant
* `GET /api/restaurants` -  returns relevant restaurants (filtered by `data`/`params`)
* `GET /api/restaurants/:id` - returns the specific restaurant
* `GET /api/restaurants/:id/availability` - returns the open time slots for a specific restaurant

`reservations`
* `GET /api/reservations/:id` - returns the reservation
* `GET /api/user/:id/reservations` - returns the user's reservations
* `PATCH /api/reservations/:id` - edit the reservation
* `POST /api/restaurants/:id/reservation` - create a reservation for a specific restaurant
* `DELETE /api/reservations/:id` - delete the reservation

`reviews`
* `GET /api/reviews/:id` - returns a specific review
* `GET /api/restaurants/:id/reviews` -  returns restaurant's reviews
* `POST /api/restaurants/:id/reviews` - create a review for a specific restaurant
* `PATCH /api/reviews/:id` - edit a specific review
* `DELETE /api/reviews/:id` - deletes a specific review