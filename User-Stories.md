

## User Experience for Flight Log App

### 1. Account Management and Guest Access
- **Account Creation, Log In, and Log Out**
  - Users can sign up, log in, and log out.
  - Users not logged in will only see the landing page.
    - There are dedicated buttons for sign up and log in.
    - Clicking these buttons opens modal pop-ups with respective forms for sign up and login.
- **Demo Login**
  - Users can use a demo login to try the site.
  - There is a dedicated demo login button on the login modal.
  - Clicking the demo login button signs in the user with a demo user account.
- **Access Restrictions**
  - Users cannot use any messaging or flight log features without logging in.
  - Users not logged in will only see the landing page.
- **Logged In User Experience**
  - Logged in users are directed to the main page.
  - The main page includes a navigation bar, a launch site list, a flight log, and a user management section.
  - Logged in users will see a dedicated Logout button from the profile dropdown in the user management section.
- **Logged Out User Experience**
  - Logged out users are directed back to the landing page.

### 2. Launch Sites
- **Creating Launch Sites**
  - As a user, I want to create new launch sites with details such as name, location, and description, and submit them for approval.
  - Once submitted, the site appears with an unvalidated tag until an admin approves it.
- **Reading Launch Sites**
  - As a user, I want to view a list of all launch sites, including details like name, location, description, and validation status.
- **Updating Launch Sites**
  - As a user, I want to update the information of launch sites I have created, including name, location, and description.
  - Any user can submit updates or official reviews to a launch site page.
- **Deleting Launch Sites**
  - As a user, I want to delete launch sites that I have created if they are no longer relevant.

### 3. Flights
- **Creating Flights**
  - As a user, I want to log new flights by providing details such as date, duration, launch site, and personal notes.
  - I want to attach these flights to a specific launch site.
- **Reading Flights**
  - As a user, I want to view a list of all my logged flights with details like date, duration, launch site, and notes.
  - I want to see a summary of flights attached to each launch site.
- **Updating Flights**
  - As a user, I want to update the details of flights I have created, including date, duration, launch site, and notes.
  - There is a dedicated update button for each flight, which opens a modal pop-up with a form to update the flight details.
- **Deleting Flights**
  - As a user, I want to delete flights that I have created if they are no longer relevant.

### 4. Comments
- **Creating Comments**
  - As a user, I want to add comments on other users' flights to share my thoughts and feedback.
- **Reading Comments**
  - As a user, I want to view all comments on a flight to see what others have said.
- **Updating Comments**
  - As a user, I want to update my own comments if I need to correct or add information.
- **Deleting Comments**
  - As a user, I want to delete my own comments if they are no longer relevant or appropriate.

### 5. Site Message Boards (Bonus)
- **Creating Posts**
  - As a user, I want to create new posts on the message boards of launch sites to initiate discussions or share information.
- **Reading Posts**
  - As a user, I want to read all posts on the message boards of launch sites to stay informed and engage with the community.
- **Updating Posts**
  - As a user, I want to update my own posts on the message boards if I need to correct or add information.
- **Deleting Posts**
  - As a user, I want to delete my own posts if they are no longer relevant or appropriate.

### 6. Direct Messages Between Users (Bonus)
- **Creating Direct Messages**
  - As a user, I want to send direct messages to other users to have private conversations.
- **Reading Direct Messages**
  - As a user, I want to view all direct messages between myself and another user to keep track of our conversations.
- **Updating Messages**
  - As a user, I want to update messages I have sent if I need to correct or add information.
- **Deleting Messages**
  - As a user, I want to delete messages I have sent if they are no longer relevant or appropriate.
