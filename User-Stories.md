# User Stories

## Users 

### Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email and preferred password on a clearly laid out form.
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
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying a splash page.
      * So that I can easily log out to keep my information secure.

## Friending

### Add a friend
* As a logged in user, I want to be able to add a friend and create a bill with any friend.
  * When I create a bill with a user, the user is automatically added to my friend list.
  * When I am logged in, I want to be able to add users to my friends list by entering their email
### See friends list
* As a logged in user, all my friends are displayed in a list on the left.
  * When I click on a friend, I want to be able to see expenses ONLY with that friend
  * When I am on the `/dashboard`, `/friends`, `/allexpenses` pages:
      * I am able to see my friends list and click on each individual friend
### Remove a friend
* As a logged in user, I want to be able to remove people from my friends list using a button
  * When I am on the `/friends/:id` page, I am able to remove someone from my friends list if there is no outstanding balance

## Bills

### Creating an expense
* As a logged in user, I want to be able to create an expense with other users

### Reading expenses
* As a logged in user, I want to be able to see all my expenses, both outstanding and settled

### Updating expenses
* As a logged in user, I want to be able to update any expenses I created

### Deleting expenses
* As a logged in user, I want to be able to delete any expenses I created

## Comments

### Creating a comment on an expense
* As a logged in user, I want to be able to leave comments behind on expenses I am involved in

### Readings expense comments
* As a logged in user, I want to be able to read my comments and other comments users have made on our associated bills

### Updating expense comments
* As a logged in user, I want to be able to update any comments I made

### Deleting comments
* As a logged in user, I want to be able to delete comments I made

## Balance

### Reading balance
* As a logged in user, I want to be able to view my total balance and my balance with a single person

### Updating balance with another user
* As a logged in user, I want my balance to update when I create an expense or pay someone some amount