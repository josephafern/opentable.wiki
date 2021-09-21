# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### users
* `POST /api/users` - creates a new user
* `GET /api/users/:userId` - show page info for user profile
* `DELETE /api/users/:userId` - deletes a user and their corresponding info
### restaurants
* `GET /api/restaurants` - returns the restaurant information for the Restaurant Search / Index / Profile feature
* `GET /api/restaurants/:restaurantId` - show page info for restaurant profile
* `POST /api/restaurants` - creates a new restaurant
* `DELETE /api/restaurants/:restaurantId` - deletes restaurant
### reviews
* `GET /api/reviews/:reviewId` - show page for individual review
* `POST /api/reviews` - creates a new review
* `DELETE /api/reviews/:reviewId` - deletes review 

