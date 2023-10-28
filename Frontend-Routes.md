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

## `/`

This page displays a list of the restaurants available to the user and will be the first page a logged in user sees. This page also includes a nav bar, which allows the user to modify their shopping cart, signup, login, and logout.

* `GET /`

## `/:restaurantId`

This page displays restaurant details as well as the menu and reviews for a restaurant. This page also includes a nav bar, which allows the user to modify their shopping cart, login, and logout.

* `GET /:restaurantId/reviews`
* `GET /:restaurantId/menuItems`
* `POST /:restaurantId/reviews`
* `PUT /reviews/:reviewId`
* `DELETE /reviews/:reviewId`

## `/checkout`

This page will be where the user enters their payment information.

* `GET /shoppingCart`
* `GET /session`

## /restaurantId/manage

This page will be where the user can manage(get/edit/delete) his restaurants by id.

* `GET /restaurantId`
* `PUT /restaurantId`
* `DELETE /restaurantId`

## /new

This page will be where the owner can create a new restaurant.

* `POST /`

## /restaurantId/manage/items

This page will be where the user can get all items, manage(edit/delete) a menu item for their restaurant.

* `GET /restaurantId/menuItems`
* `PUT /menuItems/menuItemId`
* `DELETE /menuItems/menuItemId`


## /restaurantId/menuItems/new

This page will be where the user can create a menu item for their restaurant.

* `POST /menuItems`


## /search

This page will display the search results if a user searches for a particular restaurant name.

* `GET /restaurants`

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
* `DELETE /shoppingCartItems/:shoppingCartItemId`
* `GET /login`
* `GET /signup`
