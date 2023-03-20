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