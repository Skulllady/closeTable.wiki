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

## Individual Restaurant Page
### `/restaurants/:id`
An individual restaurant's page displays information about the said restaurant, including name, location, phone number, reservation availability, price level, rating, and reviews. The main sections include `Overview, Photos, Menu, Reviews, Twitter?`
* `GET /restuarants/:id`
* `POST /restaurants/:id/review`
* `POST /restaurants/:id/reservation`

## User Page
### `/user/:id`
A user's page, allows them to check on any reservations made, and track all previous reservations, as well as details of the user's account.
* `GET /user/:id`

### 
