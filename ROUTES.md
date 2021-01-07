# Routes

## API Routes

| Route                    | Method | Description                           |
| ------------------------ | ------ | ------------------------------------- |
| /users                   | POST   | User sign up action                   |
|                          | GET    | Get all users.                        |
| /users/:id               | GET    | User page                             |
|                          | PATCH  | Editing user details                  |
| /users/:id/lifts/:id     | POST   | Post the weight/reps for your lift    |
|                          | GET    | Get the weight/reps for your lift     |
| /users/:id/gains         | POST   | Post gains for the week & total gains |
|                          | GET    | Get gains for the week & total gains  |
| /users/:id/losses        | POST   | Post losses for the week & total loss |
|                          | GET    | Get losses for the week & total loss  |
| /users/:id/exercises/:id | POST   | Post the time you performed exercise  |
|                          | GET    | Get the time you performed exercise   |
| /users/signin            | POST   | Sign in                               |
| /lifts                   | GET    | List all lifts                        |
|                          | POST   | Create a new lift                     |
| /lifts/:id               | GET    | Show a lift                           |
| /exercises               | GET    | List all exercises                    |
|                          | POST   | Create a new exercise                 |
| /exercises/:id           | GET    | Show an exercise                      |
| /gai               | GET    | Get all the comments in chat          |
|                          | POST   | Post comment in the chat              |
| /comments/:id            | GET    | Get specific comment in chat          |
|                          | DELETE | Delete a comment in the chat          |

## Front End Routes

| Route                         | Description                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| /                             | Home page, Video Player and Chat Box.                                                                   |
| /forums                       | Forum of threads for discussion                                                                         |
| /u/me                         | Current User's Page With Avatar and any information they'd like to share                                |
| /u/:userid/edit               | User profile edit page                                                                                  |
| /thread/:id                   | A thread in the forum for discussion                                                                    |
| /thread/:id/post/:id          | The card for a specific post in the thread                                                              |
