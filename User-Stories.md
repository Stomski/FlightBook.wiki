### Account Management and Guest Access

#### Sign Up
As an unregistered and unauthorized user, I should be able to sign up for the website by clicking the "Sign Up" button.
- When I click the "Sign Up" button, a modal appears that contains the signup form.
- The form has fields for my email, username, first name, last name, and password, with a "Submit" button below.
- The submit button should redirect me to the main page if form validations pass.
- If I enter invalid data on the sign-up form, the website should inform me of the validations I failed to pass.
- I can try again without needing to refill forms I entered valid data into.

#### Log In
As an unregistered and unauthorized user, I should be able to log in by clicking the "Log In" button.
- When I click the "Log In" button, a modal appears that contains the log in form.
- The log in form has the fields email/username and password, with a "Log In" button below.
- The log in button should redirect me to the main page if form validations pass.
- If I enter invalid data on the log-in form, the website should inform me of the validations I failed to pass.
- I can try again without needing to refill forms I entered valid data into.

#### Demo User
As an unregistered and unauthorized user, I should be able to sign in as a demo user.
- On the landing page, I should see a "Demo User Log In" button next to the "Sign Up" and "Log In" buttons.
- Clicking the demo login button signs me in with a demo user account.

#### Log Out
As a logged in user, I should be able to log out from the User Management dropdown menu.
- On the dropdown menu, there is a "Log Out" button.
- When clicked, I am logged out and redirected to the landing page.

#### Access Restrictions
As an unregistered and unauthorized user, I should only see the landing page and be restricted from accessing messaging or flight log features.

#### Logged In User Experience
As a logged in user, I should be directed to the main page, which includes a navigation bar, a launch site list, a flight log, and a user management section.
- I should see a dedicated "Logout" button from the profile dropdown in the user management section.

#### Logged Out User Experience
As a logged out user, I should be directed back to the landing page.

### Launch Sites

#### Creating Launch Sites
As a user, I want to create new launch sites with details such as name, location, and description, and submit them for approval.
- There should be a form for submitting new launch sites.
- Once submitted, the site appears with an unvalidated tag until an admin approves it.

#### Reading Launch Sites
As a user, I want to view a list of all launch sites, including details like name, location, description, and validation status.
- There should be a launch site list view that displays these details.

#### Updating Launch Sites
As a user, I want to update the information of launch sites I have created, including name, location, and description.
- There should be an update button for each launch site I created, which opens a modal pop-up with a form to update the details.

#### Deleting Launch Sites
As a user, I want to delete launch sites that I have created if they are no longer relevant.
- There should be a delete button for each launch site I created, allowing me to remove the site.

### Flights

#### Creating Flights
As a user, I want to log new flights by providing details such as date, duration, launch site, and personal notes.
- There should be a form for logging new flights, with fields for date, duration, launch site, and notes.

#### Reading Flights
As a user, I want to view a list of all my logged flights with details like date, duration, launch site, and notes.
- There should be a flight log view that displays these details.
- I want to see a summary of flights attached to each launch site.

#### Updating Flights
As a user, I want to update the details of flights I have created, including date, duration, launch site, and notes.
- There should be an update button for each flight, which opens a modal pop-up with a form to update the details.

#### Deleting Flights
As a user, I want to delete flights that I have created if they are no longer relevant.
- There should be a delete button for each flight, allowing me to remove the flight.

### Comments

#### Creating Comments
As a user, I want to add comments on other users' flights to share my thoughts and feedback.
- There should be a form for adding comments on flight pages.

#### Reading Comments
As a user, I want to view all comments on a flight to see what others have said.
- There should be a comment section on flight pages displaying all comments.

#### Updating Comments
As a user, I want to update my own comments if I need to correct or add information.
- There should be an edit button for each comment I made, allowing me to update it.

#### Deleting Comments
As a user, I want to delete my own comments if they are no longer relevant or appropriate.
- There should be a delete button for each comment I made, allowing me to remove it.

### Site Message Boards (Bonus)

#### Creating Posts
As a user, I want to create new posts on the message boards of launch sites to initiate discussions or share information.
- There should be a form for creating new posts on launch site message boards.

#### Reading Posts
As a user, I want to read all posts on the message boards of launch sites to stay informed and engage with the community.
- There should be a message board view on launch site pages displaying all posts.

#### Updating Posts
As a user, I want to update my own posts on the message boards if I need to correct or add information.
- There should be an edit button for each post I made, allowing me to update it.

#### Deleting Posts
As a user, I want to delete my own posts if they are no longer relevant or appropriate.
- There should be a delete button for each post I made, allowing me to remove it.

### Direct Messages Between Users (Bonus)

#### Creating Direct Messages
As a user, I want to send direct messages to other users to have private conversations.
- There should be a form for sending direct messages to other users.

#### Reading Direct Messages
As a user, I want to view all direct messages between myself and another user to keep track of our conversations.
- There should be a direct message inbox where I can view my conversations with other users.

#### Updating Messages
As a user, I want to update messages I have sent if I need to correct or add information.
- There should be an edit button for each message I sent, allowing me to update it.

#### Deleting Messages
As a user, I want to delete messages I have sent if they are no longer relevant or appropriate.
- There should be a delete button for each message I sent, allowing me to remove it.