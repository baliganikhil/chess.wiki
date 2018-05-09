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

