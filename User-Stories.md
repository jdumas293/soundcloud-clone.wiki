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
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.


## Tracks

### Listen to Track
- As a logged in user, I can listen to tracks posted by other users.
- Tracks can be played via the track card or single track page.
- Tracks can be listened to via the audio player located in the footer.
- As an unregistered user I do not have access to listen to tracks posted by other users.

### Create track
- As a logged in user, I can upload a new track.
- The upload button is located in the nav and can be accessed from any page.
- If the user enters invalid data, validation errors will assist them in re-entering valid data.
- As an unregistered user, I cannot upload a new track.

### Update Track
- As a logged in user, I can update tracks that I have posted.
- Users can edit tracks they have posted with the edit button located on the profile page.
- If the user enters invalid data in the edit form, validation errors will assist them in re-entering valid data.
- As an unregistered user, I cannot update tracks or access the profile page.

### Delete Track
- As a logged in user, I can delete a track that I have posted.
- Users can find the delete track button on the profile page.
- If the delete fails, a message will let the user know that the deletion was unsuccessful.
- As an unregistered user, I cannot delete tracks or access the profile page.


## Comments

### View Comments
- As a logged in user, I can view comments left on other users tracks.
- Users can find comments left by other users on the single track page.
- As an unregistered user, I cannot view comments left on other users tracks.

### Create Comment
- As a logged in user, I can create comments on other users tracks.
- Users can create comments on tracks by visiting the single track page.
- If a user enters too much in the comment body, validation errors will let them know.
- As an unregistered user, I cannot create comments on other users tracks.

### Update Comment
- As a logged in user, I can update a previously written comment.
- Users can edit comments with the edit button located next to each comment they own.
- If a user enters too much in the comment body, validation errors will let them know.
- As an unregistered user, I cannot update any comments.

### Delete Comment
- As a logged in user, I can delete a previously written comment.
- Users can delete comments with the delete button located next to each comment they own.
- If the delete fails, a message will let the user know the deletion was unsuccessful.
- As an unregistered user, I cannot delete any comments.