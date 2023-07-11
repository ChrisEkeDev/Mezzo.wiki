# User Stories

## Users

### Sign Up
 * As an unauthenticated and unauthorized user, I want to be able to sign up to use the app via the sign up form
   * When I am on the “/sign-up” route:
     * I would like to be able to enter a unique email, a secure and preferred password, on a sign-up form
     * I would like the app to sign me in when valid data is entered into the form
     * I should then have access to my music dashboard
   * When invalid data is entered in on the sign-up page:
     * I would like to be made aware of an errors and see a clear message of how to correct the error
     * I would like all valid data to persist through form submission, if errors are present

### Sign In
 * As a user with an account, I want to be able to sign in to my account so that I can use the app via the sign in form
   * When I am on the “/sign-in” route:
     * I would like to be able to enter my unique email and secure password on the sign in form
     * I would like the app to sign me in when valid date is entered into the form
     * I should then have access to my music dashboard
   * When invalid data is entered on the sign in page:
     * I would like to be made aware of an errors and see a clear message of how to correct the error
     * I would like all valid data to persist through form submission, if errors are present

### Demo User
 * As an unauthorized user, I would like an clear button on both “/sign-in” and “/sign-up” routes that allows me to use the app as a guest without entering any credentials
   * When I am on the “/sign-in” and “/sign-up” route:
     * I would like to be able to click a clearly visible button to login as a guest user
     * I would like the app to authenticate me and grant access to the app
      * So that I can test the app’s features and functionality without needing to enter credentials

### Sign Out
 * As an authenticated user, I want to sign out via an easy to find sign out button on the navigation bar
   * While on any page of the site:
     * I would like to be able to clearly find the navigation bar and profile icon to logout out of the account.
     * I would like to click the button and be redirected to the landing page keeping my information secure

## Artists

### Artist Creation
 * As an authenticated user, i want to be able to add an artist to the app, so that I am able to add songs
   * While on any page of the site:
     * I would like to be able to clearly find the button that allows me to initiate creating a new artist and redirects me to the create new artist page
     * I would like to be able to specify the name, bio, and upload an image for the artist and then submit the creation of the artist and be redirected to the artists page
   * When invalid data is entered on the create new artist page:
     * I would like to be made aware of an errors and see a clear message of how to correct the error
     * I would like all valid data to persist through form submission, if errors are present
### View Artists
 * As an authenticated user, I want to be able to view all artists on the app, so that I am able to see what songs they have made
   * While on any page of the site:
     * I would like to be able to clearly find and identify the button that allows me to view artists on the app
     * I would like to select an artist of my choosing and be redirected to their artist page
      * So that I can listen to their songs and  view information about the artist

### Updating Artists
 * As an authenticated and authorized user, I want to be able to change the information of an artist I created, so that I share up to date information with the users of the app
   * While on the artist page of an artist I created:
     * I would like to be able to easily identify the button that allows me to manage the artist and their information
     * I would like to be able to select an option that clearly identifies it will allow me to update the artist and redirect me to the update artist page
     * I would like all fields to populated with information, i have entered previously, so I that I only have to enter the information that I want to change
     * Once, I submit my changes, I would like to be redirected to the artist page and see the update information
   * When invalid data is entered on the update artist page:
     * I would like to be made aware of an errors and see a clear message of how to correct the error
     * I would like all valid data to persist through form submission, if errors are present
### Deleting Artists
 * As an authenticated and authorized user, I want to be able to delete an artist that I created from the app, so that I can remove their information and songs
   * While on the artist’s page that I created:
     * I would like to be able to easily identify the button that allows me to manage the artist and their information
     * I would like to be able to select an option that clearly identifies it will allow me to delete the artist
     * I would like to be able to confirm my decision and be made aware of any other effects that may result in the deletion of the artist
      * So that I can permanently delete the artist from the app

## Songs

### Song Creation
 * As an authenticated and authorized user, i want to be able to add a song to the artist i created on the app, so that I can share songs created by the artists
   * While on the artist page of an artist I created:
     * I would like to be able to clearly find the button that allows me to initiate creating a new song for the artist and redirects me to the create new song page
     * I would like to be able to specify the name, description, and upload audio for the song and then submit the creation of the song and be redirected to the artists page that shows the newly added song
   * When invalid data is entered on the create new song page:
     * I would like to be made aware of an errors and see a clear message of how to correct the error
     * I would like all valid data to persist through form submission, if errors are present

### Viewing and Listening to Songs
 * As an authenticated user, I want to be able to view all songs on the app, so that I am able to listen to songs that have been made
   * While on any page of the site:
     * I would like to be able to clearly find and identify the button that allows me to view songs on the app
     * I would like to select a song of my choosing and be able to hear the song I selected play
      * So that I can listen to music on the app

### Updating Songs
 * As an authenticated and authorized user, I want to be able to change the information of a song I uploaded , so that I share up to date information with the users of the app
   * While on any page that lists the songs and is a song I uploaded:
     * I would like to be able to easily identify the button that allows me to manage the song and its information
     * I would like to be able to select an option that clearly identifies it will allow me to update the song and redirect me to the update song page
     * I would like all fields to populated with information, i have entered previously, so I that I only have to enter the information that I want to change
Once, I submit my changes, I would like to be redirected to the previous page I was on and listen and/or view the updated information
   * When invalid data is entered on the update song page:
     * I would like to be made aware of an errors and see a clear message of how to correct the error
     * I would like all valid data to persist through form submission, if errors are present

### Deleting Songs
 * As an authenticated and authorized user, I want to be able to delete an song that I uploaded from the app, so that I can remove the song from the app
   * While on any page that lists the songs and is a song I uploaded:
     * I would like to be able to easily identify the button that allows me to manage the song and its information
     * I would like to be able to select an option that clearly identifies it will allow me to delete the song
     * I would like to be able to confirm my decision and be made aware of any other effects that may result in the deletion of the song
      * So that I can permanently delete the song from the app
