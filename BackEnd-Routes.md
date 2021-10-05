# Back-End Routes

## Users
 - POST `/api/users`   ⇒ allows user to create a new account and sign up

## Restaurant Listings
 - GET `/api/restaurants/` ⇒ allows user to view all restaurants listed
 - GET `/api/restaurants/:id`  ⇒ allows user to view a specific restaurant
 - GET `/api/search`  ⇒ allows user to search for a restaurant and can view a list of results

## Reservations
 - GET `/api/reservations`  ⇒ allows user to view all their reservations
 - POST `/api/reservations`   ⇒ allows user to create a reservation
 - PUT `/api/reservations/:id`   ⇒ allows user to update a reservation
 - DELETE `/api/reservations/:id` ⇒ allows user to delete a reservation


## Reviews and Ratings
 - GET `/api/restaurants/:id/reviews` ⇒  allows user to view all reviews and ratings on a restaurant
 - POST `/api/restaurants/:id/reviews`  ⇒  allows user to create a review/rating on a restaurant
 - PUT `/api/restaurants/:id/reviews/:id`  ⇒ allows the user to update their review/rating
 - DELETE `/api/restaurants/:id/reviews/:id`  ⇒ allows the user to delete their review/rating


## Favorites - Future Implementation
 - POST `/api/favorites`  ⇒ allows user add a restaurant to their favorites list
 - GET `/api/favorites` = > allows user to view a list of their favorited restaurants
 - DELETE `/api/favorites/:id`  ⇒ allows user to delete a favorited restaurant from their favorites list