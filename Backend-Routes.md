This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Auth/Users
* GET /login
* POST /login
* GET /signup
* POST /signup

# Restaurants
* GET /restaurants
* GET /restaurants/:restaurantId
* POST /restaurants
* PUT /restaurants/:restaurantId
* DELETE /restaurants/:restaurantId

# Menu Items
* GET /restaurants/:restaurantId/items
* GET /restaurants/:restaurantId/items/:itemId
* POST /restaurants/:restaurantId/items
* PUT items/:itemId
* DELETE items/:itemId

# Shopping Cart
* GET /shopping-cart/:shopping-cartId
* POST /users/:userId/shopping-cart
* PUT /shopping-cart/:shopping-cartId
* DELETE /shopping-cart/:shopping-cartId

# Reviews
* GET /restaurants/:restaurantId/reviews
* POST /restaurants/:restaurantId/reviews
* PUT /reviews/:reviewId
* DELETE /reviews/:reviewId
* GET /users/:userId/reviews
* GET reviews/:reviewId

# Shopping Cart Items
* GET /shopping-cart/:shopping-cartId/shopping-cart-items
* POST /shopping-cart/shopping-cartId/shopping-cart-items
* PUT /shopping-cart-items/:shopping-cart-itemsId
* DELETE /shopping-cart-items/:shopping-cart-itemsId