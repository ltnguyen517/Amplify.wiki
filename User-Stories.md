# User Stories
## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for an account on Amplify via a sign up form.
  * When on the `/signup` page:
    * I would like to be able to input a unique username, utilize my own email address, and upload a profile picture of my choosing.
    * Upon completion of signup, I want to be logged in automatically and redirected to the home page.
  * When I enter invalid data on the signup form:
    * I want the website to inform me about what should be corrected for sign up.
    * I want my data repopulated, except for my password, in order for me to make the required changes.
### Log in
* As an unauthorized and registered user, I would like the ability to log in to my account using a login form.
  * When on the `/login` page:
    * I would like to be able to enter my email or username and password on a laid out form.
    * Amplify should then log me in successfully.
  * When I enter invalid data:
    * I would like the form to detail what I need to fix.
    * I want the form to repopulate my data except for my password so that I can make the required changes.
### Demo User
* As a new user to the website, I would like to see sign up and login buttons.
  * The signup and login buttons should direct me to the respective signup and login pages.
    * When on either of these pages, I should be able to login as a demo user to access the website without the requirement to sign up.
      * The demo user should gain access to the same site functionality as a normal signed up user.
### Log Out
* As a logged in user, I would like to log out via a log out button on the navigation bar
  * Logging out should be accessible at any page within the website.
  * Upon log out, I should be redirected to the home page.

***
## Playlists
### Viewing Playlists
* Whether I am a logged in or logged out user, I would like to have the ability to see public playlists.
  * Being a logged in user and viewing a playlist:
    * I want to be able to listen to the playlist
    * I want to be able to like a song thats in a playlist
    * I would like to follow a playlist which will be automatically added to my own playlist list
    * I would like to click into the owner of a playlist and see the user profile
  * Being a logged out user and viewing a playlist:
    * I want to be able to view a playlist's contents
    * I want to be able to click into the owner of a playlist and see the user profile
    * I should not be able to follow a playlist and/or play a song.
### Creating Playlists
* If I'm logged in, I want to be able to create my own playlist:
  * Upon creation of a playlist, I want to give it a photo, title, and description
  * Upon completion of making a playlist, I want to have the option to add songs into it
  * I would also like to have the ability to remove songs from my playlist
* If I'm logged out, I should not be able to create a playlist and if I do try, I should be redirected to the login page.
### Update Playlists
* If I'm logged in and viewing my own playlists:
  * I should have the ability to edit my playlist 
    * If I choose to update my playlist, an update form should repopulate my current data
    * I would like to be able to edit the playlist's photo, title, and description
* If I'm logged out, I should not be able to edit my playlists
### Delete Playlists
* If I'm logged in and viewing my own playlists:
  * I should have the ability to delete my playlist(s)
  * I should only be able to delete playlists created by me
  * Upon deletion of a playlist, the playlist should no longer exist but the songs within the deleted playlist should still be in the 
    database
* If I'm logged out, I should not be able to delete my playlist(s)

***
## Followers
### Viewing Followers
* If I'm a logged in user:
  * I want the capability to see a list of people who follow me
  * I want the capability to see a list of people who I follow at the moment
* If I'm logged out:
  * I should not be able to see a list of followers 
### Following a User
* If I'm logged in, I should be able to follow a specific user and as a result, see the playlists of the user I followed on my splash page
* If I'm logged out, I should not be able to follow a specific user
### Unfollowing a Specific User
* If logged in:
  * I would like the ability to unfollow a user which will as a result remove them from my following list
    * Doing this would lead to me not viewing the unfollowed user's playlists on my splash page
* If logged out:
  * I would not be able to unfollow user(s)

***
## Search
### Querying
* All users and nonusers can utilize the search bar to find songs, playlists, artists, and albums
* Only logged in users can play songs, add songs to their playlists, like specific songs of their choosing from querying results on the search bar

***
## Songs
### Viewing Songs
* Users and nonusers should be able to see songs within albums or playlists
  * If logged in:
    * I want to play a song
    * I would like to like a song and add it to one of my playlists
  * If logged out:
    * I would not have the ability to listen to a song, add it to my playlist, or like it. 

***
## Artists
### Viewing Artists
* As a user, I would like to view an artist's profile page
  * If logged in:
    * I want the ability to play an artist's music and see their albums
  * If logged out:
    * I should be able to view an artist's albums but not be able to play their songs

***
## Albums
### Viewing Albums
* Whether I am a logged in or logged out user, I should be able to view an album:
  * If logged in:
    * I should be able to play a specific song within the album or play the album
    * I should be able to add songs from albums to my playlist(s) or like them so that they can be added to my liked songs folder
  * If logged out:
    * I should not be able to listen to songs, like songs, or add songs to a playlist