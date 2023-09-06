# Yelp Clone Stories

***

# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* I would like the signup option to only appear when there is no current user
* When I'm on the signup form:
   * I would like to be able to enter my email, username, preferred password, and zipcode on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.
## Login
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* I would like the login option to only appear when there is no current logged-in user
* When I'm on the login form:
   * I would like to be able to enter my email and password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the login form.
* When I enter invalid data on the log-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clearly labelled _"Demo User"_ button next to the signup and login options that log me in as a demo user
* When I'm logged in as the demo user:
   * I would like to be able to access all the info and functionalities that a regular user has the permissions for.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


# Businesses

## Create a Business
* As a logged-in user I would like to be able to create a business.
   * I would like a button to "Add a Business" in the navigation bar to appear for logged in users that redirects to a form to create a new business on the site.
* On the "Add a Business" form: 
   * There are inputs to take all the relevant data for a new business posting i.e. location, website, phone number, and optional: pricings, hours, amenities, categories, and photos.
   * I'd like there to be validators ensuring viable data is passed to the form and messages to the user upon submission that clearly state what is missing or what data they inputted that is not accepted. (Invalid form submissions will re-populate data)
   * Once a business is created, site should redirect to that specific business's page for continuity.
## View a Business
* As a logged in or logged out user:
   * I want to be able to click my profile and see a list of all my businesses:
      * The list of my businesses on my profile, labelled "My Businesses", shall be clickable and redirect me to the detail page of my business.
   * I want to be able to view a selection of the most recently reviewed businesses on the home page:
      * On this home page, I should be able to see the 12 most recently reviewed businesses along with profile of the poster, review out of 5 stars and the review text preview.
   * I want to be able to click on a business and be redirected to the business's page on the site:
      * Once on the business's page, I would like to see all the business's associated info and reviews.
## Update a Business
* As a logged-in user I would like a button in my profile dropdown labelled "My Businesses" that would redirect to a page that lists all the businesses created by the user.
   * If the current user has no businesses yet, the page will read "You have not created a businesses yet".
* On the "My Businesses" page, there will be an edit button that will redirect to a "Update Business Form":
   * Once on the form, the inputs will be pre-populated with previous data but will implement the changes on submit and redirect the user to the relevant business's detail page.
      * The form will still have proper validations and error messages displayed to user when specific inputs are not accepted.
## Delete a Business
* As a logged-in user I would like a button in my profile dropdown labelled "My Businesses" that would redirect to a page that lists all the businesses created by the user.
   * If the current user has no businesses yet, the page will read "You have not created a businesses yet".
* On the "My Businesses" page, there will be an delete button that will prompt a modal to confirm your deletion of the business:
   * Pressing "Cancel (do not delete business)" will exit the modal and leave the business unchanged.
   * Pressing "Yes (delete this business) will close the modal and delete your business permanently. Then the site will redirect to the home page.


# Reviews

## Create a Review
* As a logged-in user only, I should be able to review businesses:
   * The creator of the business should not have the ability to review their own business.
   * User should not be able to review a business if they currently have a review for the business.
   * There should be a "Create Review" button that appears at the bottom of a business's detail page if all three prior conditions are satisfied.
* Upon clicking the "Create Review Button":
   * A modal with a mandatory rating out of 5 stars and a description box that will contain the review text will appear.
      * This modal will have validations ensuring an input for both fields and a minimum character requirement for the review text.
      * New review modal will close upon clicking background of modal and discard review. New review will be posted upon submit and if validations for review are passed.
      * Submitting a review should render my review on the site and the associated business's rating should factor in the new review without a hard refresh.
## Viewing a Review
* As a logged in or logged out user, I want to be able to view a selection of the most recent reviews:
   * On the site home page, the 12 most recent reviews will be displayed with the profile of the poster, stars given, review text preview, and the business the review is associated to.
   * User will also be able to see the most recent associated reviews of a business on that business's detail page. Below the business info will be a list of reviews sorted by most recent at the top of the list.
* As a logged in user, I want to be able to view all of my own reviews:
   * User will also be able to click on their profile to see all the reviews they have left, also in descending order of time (most recent to latest).
## Edit a Review
* As a logged in user, I would like the capability to edit reviews left by me:
   * On the business detail page where I have left a review, I would like an edit button that will allow me to edit my posted review.
   * On my profile page, I want the list of my reviews to also have an edit button that will allow me to edit each of my posted reviews.
      * Upon clicking either of these "Edit Review" buttons, a modal should pop up, pre-populated with the data from the posted review. I should be able edit the review and either click away to discard the change or press submit. Submitting a change should permanently edit the review I have left on the site with the new specifications.
      * Posted review should render the change without reloading and associated business's rating should change accordingly as well.
## Delete a Review
* As a logged in user, I would like the capability to delete reviews left by me:
   * On the business detail page where I have left a review, I would like an DELETE button that will allow me to delete my posted review.
   * On my profile page, I want the list of my reviews to also have an DELETE button that will allow me to delete each of my posted reviews.
      * Upon clicking either of these DELETE buttons, a modal should pop up with two buttons that either cancel deleting the review or confirm the deletion.
      * Confirming the delete of the review will permanently delete the review from the site and the business detail page/profile page should render this change without a site reload.

# Future Implementations

## Search
* User will be able to search businesses by name, category and location.
* User will be able to search other users by name.

## AWS for picture uploads
* Images on site will be hosted by AWS.
* User uploads to site will be linked to an AWS bucket and persist.

## Following
* Logged in users can follow and unfollow other users.
* Logged in users can view their followers and who they follow.

## Ratings
* Logged in users can rate other users comments
