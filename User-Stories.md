# Account Creation
## User Story 1
  * As a logged out user, I want to be able to log back in with my email and password, so that I can get access to the site.
## User Story 2
  * As a logged in user, I want to be able to log out, so that I can protect my user information.
## User Story 3
  * As a new user, I want to be able to create an account, so that I can interact with the site.
### Questions
  * Will the user enter a username or an email address to login?
    * User will login via email and password.
  * What routes should we use for the landing page?
    * User will use / route for basic landing page.
  * What routes should we use for login?
    * User will login via /login route or the landing page
  * What route should we use for sign up?
    * User will sign up via /sign-up route
  * What happens in the user doesn't exist yet?
    * We display a message "Invalid credentials, please check again or create an account"
  * What happens if the user enters a wrong password?
    * We display a message "Invalid credentials, please check again or create an account"
  * Should logging in use session-based authentication or token-based authentication?
    * Session-based

# Movies
## User Story 1
  * As any user, I want to be able to view movies, so that I can see what movies are available.
### Questions
  * Will users to view movies without logging in?
    * Yes
  * Will the watched button be available to users who are not logged in?
    * Yes, but clicking it will redirect them to login/sign up page.
  * What route should we use to view movies?
    * User will use route /movies/:id

# Vault
## User Story 1
  * As a logged in user, I want to be able to add movies to my vault, so that I can build a personal collection of movies.
## User Story 2
  * As a logged in user, I want to be able to delete a movie from my vault, so that I can alter my personal collection of movies. 
## User Story 3
  * As a logged in user, I want to be able to access my vault, so that I can view my personal collection of movies.
## User Story 4
  * As a logged in user, I want to be able to create & name additional vaults, so that I can better organize my collection of movies.
## User Story 5
  * As a logged in user, I want to be able to delete my additional vaults, so that I clean up my profile.
### Questions
  * Will a user who is not logged in be able to create a vault?
    * No
  * Will a user who is not logged in be able to view other users vaults?
    * No, trying will redirect them to the login/sign up page.
  * Will a user have a mix limit of vaults?
    * Yes, a user can have a max of ten vaults.
  * What route should be used to get to the list of vaults?
    * The user would use /vaults
  * What route should be used to get to the specific vault?
    * The user would use /vaults/:id

# Reviews & Watched Status
## User Story 1
  * As a logged in user, I want to be able to leave a review, so that I can share my thoughts on a movie.
## User Story 2
  * As a logged in user, I want to be able to delete my review, so that I can retract my comment.
## User Story 3
  * As a logged in user, I want to be able to edit my review, so that I can change what I wrote.
## User Story 4
  * As a logged in user, I want to be able to indicate that I have watched a movie, so I can keep track of the movies I have watched.
## User Story 5
  * As a logged in user, I want to be able to indicate that I have not watched a movie, so I can keep track of the movies I have watched.
### Questions
  * How will our user submit a review?
    * Via a review box and a button to submit.
  * What will happen if a user who is not logged in tries to submit a review?
    * We redirect them to the login login/sign-up
 

# Voting (BONUS)
## User Story 1
  * As a logged in user, I want to be able to upvote a movie, so that I can leave a positive review of the movie.
## User Story 2
  * As a logged in user, I want to be able to revoke my upvote, so that I can leave an unopinionated review of the movie. 
## User Story 3
  * As a logged in user, I want to be able to downvote a movie, so that I can leave a negative review of the movie.
## User Story 4
  * As a logged in user, I want to be able to revoke my downvote, so that I can leave an unopinionated review of the movie. 
## User Story 5
  * As an unauthorized user, I want to be able to view a movie's review, so that I can see how well or poor a movie has reviewed.


