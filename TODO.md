# Add Server side code
In this phase, server side code and persistence will be added. As part of this phase, the following capabilities will be added:

## Accounts
Users should be able to sign up and create accounts. Subsequently, they should be able to sign in.
Once the user is signed in, they should remain signed in. This information should be stored in the cookie.

Some API calls will be 'authenticated' calls - This means that users should not be able to get a valid response if the user is not signed in. The authentication is achieved by using Express middleware. If the user is not supposed to get a response, he should receive a 401 error.

The following information will be captured and stored about users (not necessarily through the sign up process)
- Name
- Username
- Email
- Hash (Encrypted version of password)
- Games Won
- Games Lost
- Games Drawn
- Points

### What's not supported in this phase
- Reset password
- Federated sign-ups (Google, FB logins)

### Technology used:
- Node.JS (ExpressJS Framework)
- MongoDB for persistence
- Mongoose (npm library)
- bcrypt (npm library)
- nodemon (npm library)

### What's in the future?
Move the account management system to AWS Cognito.

## Rooms
Chaturanga will support rooms. Rooms will be created automatically by the Chaturanga system.
Rooms are places where users can "walk" into and see players in that room.

Each room can have a maximum of 50 players. If all rooms are full, then Chaturanga will create a new room

In the room, the following information will be visible
- Room name
- Player list that has
   - player username
   - player score
   - availability

In rooms, players will be able to
- challenge other free players
- watch games that are 'watchable'

## Games

### Invitation
When a player wishes to challenge another player, the challenger has the following options
- Choose colour (white, black, random) (default: `white`)
- Timed (5 mins, 15 mins, 30 mins, 1 hr, no limit) (default: `no limit`)
- If the game is watchable by non-players (default: `true`)
- Undo allowed (default: `true`)
- Chat allowed (default: `true`)

When a player challenges another player, the challenged player gets a UI popup indicating that the player has been invited to play a game. The popup indicates the following parameters
- Challenger username
- Challenger points
- Colour of challenger
- Timing information

The challenged player can reject the request and optionally send a message, and the challenger sees this message.

### Gameplay
Every game has a unique game ID

The timer (if applicable) starts only after the white player makes the first move.
Timer will pause for up to 20 seconds in case of internet getting disconnected. After this, the timer will continue to tick down.

During the game, either user can resign.

### Piece movements
Make sure that all the pieces are able to move to the appropriate squares.
Make sure that special moves like castling and en passant are supported.

#### Undo
Player can each undo moves, all the way till the beginning of the game. However, the following are the prerequisites
- The game should be undo-able
- Each time a player wishes to undo, the opponent receives an undo permission request. Undo is done only if the opponent agrees. Otherwise, the undoer will receive a popup that indicates that the request was rejected

### Chat
If the game allows chat, then a chat window is displayed on the screen.
Players should be able to chat with each other in real time.
Players should be able to turn off chat in the middle of the game, and in this case, the opponent shouldn't be able to send messages.

## Leaderboard
The leaderboard will show the top 50 players at any given time. The _score_ of a player is calculated based on the document https://en.wikipedia.org/wiki/Chess_rating_system

# Advanced
This section describes automation in games

## AI in Chess
In this option,

https://medium.freecodecamp.org/simple-chess-ai-step-by-step-1d55a9266977