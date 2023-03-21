# User Stories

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
    * I would like the website to log me in upon successful completion of the sign-up form.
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
    * I can log out of my account and be redirected to a page displaying recent auto listings.
      * So that I can easily log out to keep my information secure.




## Car Listings
### Creating a Car Listing

* As a registered and authorized user, I want to be able to create a new car listing by filling out a form.
  * When I'm on the `/new-car` page:
    * I can enter the make, model, year, trim, body type, exterior color, interior color, and mileage of the car I want to sell.
    * I can upload photos of the car.
    * I can submit the form to create the car listing.
      * So that I can easily sell my car on the website.
### Viewing Car Listings

* As a logged in or logged out user, I want to be able to view a selection of car listings.
  * When I'm on the `/cars` page:
    * I can view the ten most recently posted car listings.
      * So that I can easily browse available cars.
### Updating a Car Listing

* As a registered and authorized user, I want to be able to update my existing car listings.
  * When I'm on the `/edit-car/:id` page:
    * I can edit the details of the car, including make, model, year, trim, body type, exterior color, interior color, and mileage.
    * I can upload new photos of the car.
    * I can submit the form to update the car listing.
      * So that I can keep my car listing up-to-date.
### Deleting a Car Listing

* As a registered and authorized user, I want to be able to delete my existing car listings.
  * When I'm on the `/cars/:id` page:
    * I can click on a "Delete" button to permanently remove the car listing.
      * So that I can remove my car listing from the website when I sell the car or change my mind about selling it.
## Reviews
### Creating a Review

* As a registered and authorized user, I want to be able to create a new review for a car by filling out a form.
  * When I'm on the `/new-review` page:
    * I can select the car I want to review from a drop-down menu.
    * I can rate the car on a scale from 1 to 5 stars.
    * I can write a review of the car.
    * I can submit the form to create the review.
      * So that I can share my opinion of a car with other users.
### Viewing Reviews

* As a logged in or logged out user, I want to be able to view reviews for a specific car.
  * When I'm on the `/cars/:id` page:
    * I can view all the reviews for the car.
      * So that I can read about other users' experiences with the car.
### Updating a Review

* As a registered and authorized user, I want to be able to update my existing reviews.
  * When I'm on the `/edit-review/:id` page:
    * I can edit the rating and/or text of the review.
    * I can submit the form to update the review.
      * So that I can keep my review up-to-date.
### Deleting a Review

* As a registered and authorized user, I want to be able to delete my existing reviews.
  * When I'm on the `/cars/:id` page:
    * I can click on a "Delete" button to permanently remove the review.
      * So that I can remove my review from the website