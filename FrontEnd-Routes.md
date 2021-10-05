# FrontEnd Routes

## Splash Page
### `/login`
This Page displays a login form
* `GET /login`
* `POST /sign-up`

### `/sign-up`
This Page displays a sign up form
* `GET /sign-up`
* `POST /sign-up`

## Home Page
### `/`
The home page displays a search bar and an array of restaurants, separated by sections.
* `GET /`
* `GET /restaurants/:id`
* `GET /restaurants/section`

## Restaurant Page
### `/restaurants/:id`
An individual restaurant's page displays information about the said restaurant, including name, location, phone number, reservation availability, price level, rating, and reviews. 
* `GET /restuarants/:id`
* `POST /restaurants/:id/reviews`
* `POST /restaurants/:id/reservation`

## User Page
### `/user/:id`
* `GET /user/:id`

### 
