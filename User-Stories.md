## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Game Listings

### Create Game Listings

* As a logged in user, I want to be able to post new Game Listing.
  * When I'm on the `/new-game` page:
    * I can write and submit a new Game Listing.
      * So that I can sell my game with others.

### Viewing Game Listings

* As a logged in _or_ logged out user, I want to be able to view a selection of game categories.
  * When I'm on the `/` page:
    * I can view the ten most recently posted games by category/genre.
      * So that I can select a game in category/genre I prefer.

* As a logged in _or_ logged out user, I want to be able to view a specific Categories/Genres and its associated Games.
  * When I'm on the `/categories/:categoryId/`, `/genres/:genreId` page:
    * I can view the content of the category/genre, as well as the associated Price and System Available.
      * So that I can see if the price of the game is within my budget and available for the system I own.

* As a logged in _or_ logged out user, I want to be able to view a specific Game and it's associated Details and Reviews.
  * When I'm on the `/games/:gameId` page:
    * I can view the content of the game, as well as the associated Details and Reviews.
      * So that I can see more information about the game before I decide on purchasing.

### Updating Game Listings

* As a logged in user, I want to be able to edit my Game Listings by clicking an Edit button associated with the Game Listings anywhere that Game Listings appears.
  * When I'm on the `/games`, `/games/:id`, or `/users/:id/game-listings` pages:
    * I can click "Edit" to make permanent changes to Game Listings I have posted.
      * So that I can fix any errors I make in my Game Listings.

### Deleting Game Listings

* As a logged in user, I want to be able to delete my Game Listings by clicking a Delete button associated with the Game Listings anywhere that FauxTweet appears.
  * When I'm on the `/games`, `/games/:id`, or `/users/:id/game-listings` pages:
    * I can click "Delete" to permanently delete a Game Listing I have posted.
      * So that I can remove my game if I decide to no longer support it.


## Cart

### Add Games to Cart

* As a logged in user, I want to be able to add new Game to my cart.
  * When I'm on the `/games/:gameId` page:
    * I can add the game to my cart.
      * So that I buy and play the game.

### Viewing Cart

* As a logged in user, I want to be able to view my cart.
  * When I'm on the `/cart` page:
    * I can view the games I've added to my cart.
      * So that I can review my order before I commit to a purchase.

### Updating Cart

* As a logged in user, I want to be able to update the quantity of a game I am purchasing.
  * When I'm on the `/cart` page:
    * I can click "Quantity" to make changes to number of a particular game I have added to my cart.
      * So that I can buy games for my Friends/Group as a gift so we can play together.

### Remove From Cart

* As a logged in user, I want to be able to remove a Game by clicking a Remove button associated with the Game in my cart.
  * When I'm on the `/cart` pages:
    * I can click "Remove" to remove a Game I have added to my cart.
      * So that I can remove a game I no longer wish to purchase.



## Orders

### Creating Orders

* As a logged in user, I want to be able to add my purchase order to my order history.
  * When I'm on the `/cart` page:
    * I can add the submit my purchase order and save it.
      * So that it's added to my previous orders.

### Viewing Orders

* As a logged in user, I want to be able to view my order history.
  * When I'm on the `/orders` page:
    * I can view the orders I've made.
      * So that I can keep track of the games I've purchased.

### Updating Order

* As a logged in user, I want to be able to update a previous order.
  * When I'm on the `/orders/:orderId` page:
    * I can click "Request Refund" to return a game I didn't like and update my order.
      * So that I can get a refund for a game that was straight cheeks.



## Reviews

### Creating Reviews

* As a logged in user, I want to be able to write a review for a game I've played.
  * When I'm on the `/cart` page:
    * I can add the write a review for a game I've played.
      * So I can support the developers and look out for my fellow player.

### Viewing Reviews

* As a logged in user, I want to be able to view my reviews.
  * When I'm on the `/game/:gameId`, `/myReviews` page:
    * I can view the reviews I've made.
      * So that I can keep track of the games I've reviewed.

### Updating Review

* As a logged in user, I want to be able to update a review.
  * When I'm on the `/game/:gameId`, `/myReviews` page:
    * I can click "Edit Review" to update a review I've made.
      * So that I can fix any errors I make in my Review.

### Deleting Review

* As a logged in user, I want to be able to delete a review I've made.
  * When I'm on the `/game/:gameId`, `/myReviews` pages:
    * I can click "Delete" to permanently delete a review I have written.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

