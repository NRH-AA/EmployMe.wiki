# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the signup page/modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login page/modal:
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
    * I can log out of my account and be redirected to a page displaying current job listings.
      * So that I can easily log out to keep my information secure.

## EmployMe
### Font Page / Job Listings / Job seekers
* As a logged in or logged out user I should be able to see a list of current jobs and positions that are open.
  * When I am logged in as an employer I can create a new job listing.
  * When I am logged in as an employer I can see a list of candidates that qualify best for what I am looking for.
  * When I am logged in as a job seeker I see jobs that are relevant to what I am looking for.

### Creating Job Listings
* As a logged in employer I should be able to create a job listing
  * I should be able to list qualifications, education, location, and wages are required for the job.
  * After posting a new job I should be taken to the job listing with a list of potential candidates.

### Viewing Job Listings
* As a logged in or logged out user I should be able to see any information posted about the job listing.
* As a job seeker I should see a list of which of my qualifications match the job requirements of the post.

### Updating a Job Listings
* As a logged in employer I should be able to edit my job listing.
  * When editing the job listing the data should be prepopulated with the current data.
  * I should be able to see the updated page after submitting the update.

### Deleting a Job Listings
* As a logged in employer I should be able to delete my job listings by clicking a delete button associated to the listing.
  * There should be a delete button on the listing front-page, in my profile, and on the job listing page itself.

### Viewing User Profiles
* As a logged in or logged out user I should be able to see public information about the user I am viewing.
  * As a logged in employer I should be able to see a list of skills, work, education and other posted information about the job seeker.
* As a logged in employer my user profile should have specific features for presenting my company

### Updating a User Profile
* As a logged in job seeker I should be able to update my user profile.
  * I should be able to add or remove skills, education, work history, ect.
* As a logged in employer I should be able to update the positions I am hiring for associated with my company.
  * I should be able to close a job listing when the position has been filled.

### Deleting a User Profile
* As a logged in user I should be able to remove my user profile or Company page.
  * I can click a "Delete" button that will hide the page from others.
  * I should be able to keep the page if I change my mind.