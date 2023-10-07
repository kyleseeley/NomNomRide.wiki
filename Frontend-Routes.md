# User-facing routes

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

This page displays an input bar for a logged out user's current location and options to log in or sign up. Once the user completes any action here, they will be redirected to the /restaurants page.

* `GET /login`
* `GET /signup`

## `/restaurants`

This page displays a list of the restaurants available to the user and will be the first page a logged in user sees. This page also includes a nav bar, which allows the user to modify their shopping cart, signup, login, and logout.

* `GET /restaurants`

## `/restaurants/:restaurantId`

This page displays restaurant details as well as the menu and reviews for a restaurant. This page also includes a nav bar, which allows the user to modify their shopping cart, login, and logout.

* `GET /restaurants/:restaurantId/reviews`
* `GET /restaurants/:restaurantId/menuItems`
* `POST /restaurants/:restaurantId/reviews`
* `PUT /reviews/:reviewId`
* `DELETE /reviews/:reviewId`

## `/checkout`

This page will be where the user enters their payment information.

* `GET /shoppingCart`
* `GET /session`

## /restaurants/new

This page will be where the user can create a new restaurant.

* `POST /restaurants`

## /menuItems/new

This page will be where the user can create a new menu item for their restaurant.

* `POST /menuItems`

## /session

This will be the user account settings page where the user can manage all of their user information, reviews, and restaurants. This page also includes a nav bar, which allows the user to modify their shopping cart, login, and logout.

* `PUT /users/:userId`
* `DELETE /users/:userId`
* `PUT /reviews/:reviewId`
* `DELETE reviews/:reviewId`
* `PUT /restaurants/:restaurantId`
* `DELETE /restaurants/:restaurantId`

## Navbar

* `GET /shoppingCart`
* `DELETE /shoppingCart`
* `GET /shoppingCartItems/:shoppingCartItemId`
* `PUT /shoppingCartItems/:shoppingCartItemId`
* DELETE /shoppingCartItems/:shoppingCartItemId`
* `GET /login`
* `GET /signup`

## `/fauxtweets/:id`

This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the FauxTweet, this page also displays an update and delete button.  Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments.  The logged in owners of those FauxComments can update or delete them.

* `GET /fauxtweets/:id`
* `POST /fauxtweets/:id/fauxlikes`
* `DELETE /fauxtweets/:id/fauxlikes`
* `POST /fauxtweets/:id/fauxcomments`
* `DELETE /fauxtweets/:id/fauxcomments`