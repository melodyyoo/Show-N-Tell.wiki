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

## Shows

### Post a show
* As a logged in user, I want to be able to post shows that have yet to be posted.
  * Every page will provide the option to do so in the top right hand corner:
    *I can create and submit a new show for others to like and leave reviews on. 

### Viewing a show
* As a logged in or logged out user, I want to be able to view a selection of the most highly rated shows.

  * When I'm on the /shows page:
    * I can view a carousel of the most popular shows. I can filter the carousel to render shows based on year, rating, popularity, or genre. 

* As a logged in or logged out user, I want to be able to view a specific show and its associated info.

  * When I'm on the /shows/:showId page:
    * I can view the content of the show, as well as the associated reviews left by other users. 
    * I can also leave a review for the show on the same page. 

### Updating shows
* As a logged in user, I want to be able to edit my shows by clicking the Edit button associated with the show whenever I am on the page for that single show.  
  * When I'm on the `/shows/:showId` page: 
    * I can click "Edit or Delete" to make permanent changes to the show I have posted so that I can fix any errors or update information for the show. 

### Deleting shows
* As a logged in user, I want to be able to delete my posted shows by clicking the "Edit or Delete" button associated with the show whenever I am on the page for that single show. 
  * When I'm on the `/shows/:showId` page: 
    * I can click "Delete" on the Edit Modal that will appear first to open the delete modal that confirms the delete in the event the user wants to delete the show. 

## Reviews

### Post a review
* As a logged in user, I want to be able to post reviews.
  * Every page related to the single show (such as `/shows/:showId` or `/reviews/:reviewId`) will provide a button on the right to do so.
    *I can post a review for that show which will appear on both pages. 

### Viewing a review
* As a logged in or logged out user, I want to be able to view reviews for a single show.

  * When I'm on the `/shows/:showId`page:
    * I can view reviews and when I click on a review it will lead me to the `/reviews/:reviewId` page where I can see the comments for that review as well. 

### Updating reviews
* As a logged in user, I want to be able to edit my reviews by clicking the "Edit your review..." button on any page that displays the single show.   
* This will open the edit review modal which gives me the option to change my star rating or the body of my review. 

### Deleting reviews
* As a logged in user, I want to be able to delete my review by clicking the "Delete" button present in the edit review modal. This will open a confirmation modal to ensure I want to delete the review.

## Profiles (3rd feature)

### Viewing a profile
* As a logged in user, I want to be able to view my profile.

  * When I'm on the `/:userId` tab:
    * I can view info about me such as my bio, how many films I've reviewed, and a list of those reviews.
  * When I'm on the `/:userId/shows` tab: 
    * I will have the option to view watched shows (shows I've left a review on) or shows I've posted on two different tabs.
  * When I'm on the `/:userId/reviews` tab: 
    * I will be able to view the reviews I've posted. 
  * When I'm on the `/:userId/likes` tab: 
    * I will be able to view a list of the recent shows and reviews I've liked.

### Updating profile
* As a logged in user, I want to be able to edit my profile by clicking the "Edit profile" button on the `/:userId` page.  
* This will open the edit profile modal which gives me the option to change my bio, profile picture, or banner. 


