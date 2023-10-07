# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

# Shopping Cart

* A user should be able to add menu items to their shopping cart
  * When a user is on /restaurants/:restaurantId page:
    * a user can add menu items to their shopping cart 
      * so that a user can fill up their cart
* A logged in user should be able to checkout from their shopping cart
  * as a logged out user, upon clicking checkout they will be redirected to the login/signup page
* A user should be able to modify quantity of items in their shopping cart
  * When a user wants to remove or increase the quantity of an item, they can just click the +- symbols next to the quantity of a shopping cart item

# Restaurants

* A logged in user should be able to create a restaurant
  * When I'm on the /new-restaurant page:
    * I can create and submit a new restaurant
      * So that I can sell my menu items
* A restaurant owner should be able to edit their own restaurant
  * when I'm on the /restaurants/:restaurantId page
    * I can click edit to modify the restaurant details
      * so that I can update any changes made to the restaurant
* A restaurant owner should be able to delete their restaurant
  * when I'm on the /restaurants/:restaurantId page
    * I can click delete to delete the restaurant page
      * so my restaurant is no longer on the website
* A user should be able to view all the restaurants on the home page
  * when I'm on the /restaurants page
    * I can view all the restaurants in the system
      * so that I can choose where I want to eat
* A user should be able to view restaurant details
  * when I'm on the /restaurants/:restaurantId page
    * I can view the restaurant's menu, details, and reviews
      * so that I can make informed decisions about this restaurant

# Reviews

* A logged in user should be able to create a review for a restaurant
  * when I'm on the /restaurants/:restaurantId page and I do not own the restaurant and do not have a review for the restaurant yet
    * I can write and submit a review
      * so that I can share my thoughts on the restaurant
* A user should be able to edit a review for a restaurant
  * when I'm on the /reviews/:reviewId page for a review that I wrote
    * I can click edit to modify the review details
      * so that I can update any changes made to the review
* A logged in user should be able to delete a review for a restaurant
  * when I'm on the /reviews/:reviewId page for a review that I wrote
    * I can click delete to delete the review
      * so my review is no longer on the restaurant page
* A user should be able to view all of the reviews for a restaurant
  * when I'm on the /restaurants/:restaurantId page
    * I can view all of the reviews for the restaurant
      * so that I can make informed decisions about this restaurant

# Menu Items

* A user should be able to view all of the menu items for a restaurant
  * when I'm on the /restaurants/:restaurantId page
    * I can view all of the menu items for the restaurant
      * so that I can choose which food I want to order
* A restaurant owner should be able to create a new menu item
  * When I'm on the /restaurants/:restaurantId/menuItems page:
    * I can create and submit new menu items
      * So that I can display the menu items I so desire
* A restaurant owner should be able to edit a new menu item
  * when I'm on the /menuItems/:menuItemId page
    * I can click edit to modify the menu item details
      * so that I can update any changes made to the menu item
* A restaurant owner should be able to delete a new menu item
  * when I'm on the /menuItems/:menuItemId page
    * I can click delete to delete the menu item
      * so my menu item is no longer in my restaurant