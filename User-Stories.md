## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality that is only available to logged in users
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Drinks
* Logged in or not I should be able to view all of highest rated drinks on the website 
  * When I am on the home page / : 
    * I should be able to see all drinks with the highest ratings
      * So that if i am unsure what to get for the hang out I could use those as references
    * I should be able to see a menu option of categories that when clicked direct me to that certain type of drink category. 
      * If I want to see a rating for a certain beer I can select the category ‘Beer’ and it will direct me to all the beers
* Logged in or not I should be able to view a selected drink and all of its reviews and ratings:
  * When I am on the selected drink page /:categoryId/:drinkId:
    * I should be able to view all the ratings and reviews left on the drink by people who have tried the drink already. 
      * I want to be able to see if enough people liked it enough for me to buy it
* As a logged in user I should be able to create a drink post for a specific kind of drink that isn’t already added to the website
  * When I am on the create drink page /create-drink:
    * I should be able to make a drink post if I was unable to find the drink I was looking for 
      * So other people, including myself, can post reviews and ratings for this drink 
* As a logged in user I should be able to edit the posted drink I made 
  * When I am on the selected drink post that I create /:categoryId/:drinkId 
    * I should be able to edit the nutritional facts or even the name of the drink without impacting the ratings or reviews. 
* As a logged in user I should be able to delete a drink post that I made 
  * When I am on the selected drink post that I create /:categoryId/:drinkId 
    * I should be able to delete that post I made, deleting all of the reviews and ratings for that drink 


## Reviews
* Logged in or not I should be able to see all reviews and ratings left on a specific drink I am looking at
  * When I am on a selected drink /:categoryId/:drinkId
    * I should see all the posted reviews of what people had to say about this drink
* As a logged in user I should be able to post a review/rating about a specific drink I am looking at
  * When I am on a selected drink /:categoryId/:drinkId
    * I should be allowed to post a review to the drink post if I haven’t made one already 
      * I should see my newly posted review and the update score when I post my review
* As a logged in user I should be able to edit a review I have made 
  * When I am on a selected drink that I made a review for /:categoryId/:drinkId
    * I should be able to select a button that allows me to change my review and/or rating 
It will update on the main page when it is submitted 
* As a logged in user I should be able to delete a review that I posted 
  * When I am on a selected drink that I made a review for /:categoryId/:drinkId
    * I should be able to select a button that allows me to delete the review that I created
      * It will update the main page when it is submitted  
