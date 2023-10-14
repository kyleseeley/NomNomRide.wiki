This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Auth/Users
* POST /login
* POST /signup
* GET /logout

# User Routes
* GET /users/
* GET /users/:userId
* GET /users/:userId/reviews

# Restaurants
* GET /restaurants
* GET /restaurants/:restaurantId
* POST /restaurants
* PUT /restaurants/:restaurantId
* DELETE /restaurants/:restaurantId
* GET /restaurants/:restaurantId/items
* POST /restaurants/:restaurantId/items
* GET /restaurants/:restaurantId/reviews
* POST /restaurants/:restaurantId/reviews
* POST /restaurants/:restaurantId/shopping-cart

# Menu Items
* GET /items/:itemId
* PUT /items/:itemId
* DELETE /items/:itemId

# Shopping Cart
* GET /shopping-cart/:shopping-cartId
* POST /shopping-cart/:shopping-cartId/shopping-cart-items
* DELETE /shopping-cart/:shopping-cartId

# Reviews
* PUT /reviews/:reviewId
* DELETE /reviews/:reviewId
* GET /reviews/:reviewId

# Shopping Cart Items
* PUT /shopping-cart-items/:shopping-cart-itemsId
* DELETE /shopping-cart-items/:shopping-cart-itemsId