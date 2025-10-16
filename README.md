[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/AVMm0VzU)
# Exam #N: "Meme Game"
## Student: s328919 AKGUN OGUZHAN 

## React Client Application Routes

/: This route is navigated to when the application starts. This is the home screen.

/questionnaire: This route is navigated to when the "Play Game", "Play anonymously" or "New Game", buttons are clicked.

/login: This route is navigated to when the "Login" button is clicked. It shows the login screen.

/profile: This route is navigated when the "Profile" button is clicked. It shows the previous games of the user as a list. It works only if user is authenticated.

/scoreboard:/id: This route is navigated when any of games in profile page is clicked. It shows the scoreboard of clicked game. "id" is the id of the game.

/gameover: This route is navigated when the user finishes the game or if time is up. It shows the game over screen and allows the user to start a new game by clicking the "New Game" button.


- Route `/`: page content and purpose
- Route `/something/:param`: page content and purpose, param specification
- ...


## Main React Components

- `Sidebar` (in `components/Sidebar.js`): This component is responsible for rendering the sidebar navigation. It takes `isLoggedIn`, `onLogin`, and `onLogout` as props to manage user authentication state and actions.
- `Login` (in `components/Login.js`): This component handles the user login functionality. It takes an `onLogin` prop, which is a function to be called when the user successfully logs in.
- `Profile` (in `components/Profile.js`): This component displays the user's profile information. It is only accessible when the user is logged in and takes an `onLogin` prop to handle login actions.
- `Questionnaire` (in `Questionnaire.js`): This component renders a questionnaire for the user to fill out. It is accessible to all users.
- `Home` (in `components/Home.js`): This component serves as the homepage of the application. It is the default route and is accessible to all users.
- `Scoreboard` (in `components/Scoreboard.js`): This component displays the scoreboard. It is only accessible when the user is logged in and can display scores based on a specific `score_id` parameter.
- `GameOver` (in `components/GameOver.js`): This component is shown when the game is over. It provides options to start a new game or view the scoreboard if the user is logged in.



- `ListOfSomething` (in `List.js`): component purpose and main functionality
- `GreatButton` (in `GreatButton.js`): component purpose and main functionality
- ...

(only _main_ components, minor ones may be skipped)


## API Server

### POST `/auth/login`
- **Purpose**: Authenticates a user using the local strategy and returns a success message along with user information.
- **Request Parameters**: None
- **Request Body Content**:
```json
{
"username": "string",
"password": "string"
}
```
- **Response Body Content**:
```json
{
    "message": "Login successful",
    "user": {
        "id": 1,
        "username": "johndoe",
        "password": "$2b$10$.OWtLCWaGvenhghIyk.elOWKHA5JpLHOFX2kDueTIvq1m7gmkTJxu"
    }
}
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Authentication successful, returns a success message and user information.
  - `401 Unauthorized`: Authentication failed, invalid username or password.
  - `500 Internal Server Error`: An error occurred during the authentication process.


### GET `/auth/logout`
- **Purpose**: Logs out the authenticated user.
- **Request Parameters**: None
- **Response Body Content**:
```json
{
    "message": "Logged out successfully"
}
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Logout successful, returns a success message.
  - `500 Internal Server Error`: An error occurred during the logout process.


  ### GET `/auth/status`
- **Purpose**: Checks if the user is authenticated and returns their authentication status along with user information if authenticated.
- **Request Parameters**: None
- **Response Body Content**:
  - If authenticated:
```json
{
"isAuthenticated": true,
"user": {
"id": "string",
"username": "string",
// other user fields
}
}
```
 - If not authenticated:
```json
{
"isAuthenticated": false
}
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Authentication successful, returns a success message and user information.
  - `401 Unauthorized`: Authentication failed, invalid username or password.
  - `500 Internal Server Error`: An error occurred during the authentication process.

### GET `/captions`
- **Purpose**: Retrieves random captions based on the provided query parameters.
- **Request Parameters**:
  - `best_caption_1`: (optional) A query parameter to filter captions.
  - `best_caption_2`: (optional) A query parameter to filter captions.
- **Response Body Content**:
```json
[
{
"id": "string",
"text": "string",
// other caption fields
},
...
]
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Captions retrieved successfully, returns an array of captions.
  - `500 Internal Server Error`: An error occurred during the captions retrieval process.


### GET `/api/memes`
- **Purpose**: Retrieves a random set of memes. The number of memes retrieved depends on whether the user is authenticated. If the user is authenticated, the number of memes retrieved is 3, otherwise it is 1.
- **Request Parameters**: None
- **Response Body Content**:
```json
[
{
"id": "string",
"url": "string",
// other meme fields
},
...
]
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Memes retrieved successfully, returns an array of memes.
  - `500 Internal Server Error`: An error occurred during the memes retrieval process.

  ### GET `/score/last`
- **Purpose**: Retrieves the last score of the authenticated user.
- **Request Parameters**: None
- **Response Body Content**:
```json
{
"score": "number",
// other score fields
}
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Score retrieved successfully, returns the last score of the authenticated user.
  - `500 Internal Server Error`: An error occurred during the score retrieval process.

  ### POST `/score`
- **Purpose**: Registers a new score for the authenticated user.
- **Request Parameters**: None
- **Request Body Content**:
```json
{
"questions": [
{
"questionId": "string",
"answer": "string",
"isCorrect": "boolean"
},
...
]
}
```
- **Response Body Content**:
  - On success:
```json
{
"message": "Score registered successfully"
}
```
  - On failure:
```json
{
"message": "Failed to register score"
}
```
  -If not authenticated:
```json
{
"error": "Only for registered users scores are saved"
}
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Score registered successfully, returns a success message.
  - `401 Unauthorized`: Indicates that the user is not authenticated.
  - `500 Internal Server Error`: An error occurred during the score registration process.

  ### GET `/score/`
- **Purpose**: Retrieves the score details for a specific score ID for the authenticated user.
- **Request Parameters**: None
- **Response Body Content**:
```json
{
"score_id": "string",
"user_id": "string",
"score": "number",
// other score fields
}
```
- **Response Status Codes and Possible Errors**:
  - `200 OK`: Score details retrieved successfully.
  - `500 Internal Server Error`: Failed to fetch the score due to a server error.


## Database Tables

- Table `users` - Stores information about registered users. 
id: unique identifier
username: username of user
password: hashed password of user

- Table `captions` - 
id: unique identifier
text: text of caption

- Table `memes` - 
id: unique identifier
image: url of meme
best_caption_1: id of best caption
best_caption_2: id of best caption
(best_captions are foreign key references to captions table)

- Table `scores` - 
id: unique identifier for each game
user_id: id of user that played the game
questions: array of questions that user answered in one game.


## Screenshots

![Screenshot4](./client/src/assets/images/screenshot4.jpg)

![Screenshot5](./client/src/assets/images/screenshot5.jpg)

![Screenshot1](./client/src/assets/images/screenshot1.jpg)

![Screenshot2](./client/src/assets/images/screenshot2.jpg)

![Screenshot3](./client/src/assets/images/screenshot3.jpg)

## Users Credentials


usarname: johndoe
password: testpassword

username: asd
password: asd

- username, password (plus any other requested info)
- username, password (plus any other requested info)
