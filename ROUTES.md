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
| /gains/:id               | GET    | Get user's total gains                |
| /losses/:id              | GET    | Get user's total losses               |


## Front End Routes

| Route                         | Description                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| /                             | Home Menu                                                                                               |
| /lifts                        | List of Lifts to choose                                                                                 |
| /lifts:liftid                 | Add stats of your lift to your profile                                                                  |
| /lifts/new                    | Adding a new lift                                                                                       |
| /exercises                    | List of Lifts to choose                                                                                 |
| /exercises/:exerciseid        | Add stats of your exercise to your profile                                                              |
| /exercises/new                | Adding a new exercise                                                                                   |
| /u/me                         | Current User's Page With Avatar and any information they'd like to share                                |
| /u/:userid/edit               | User profile edit page                                                                                  |
| /u/:userid                    | User's profile and stats.                                                                               |
| /search                       | search for users with similar stats as you                                                              |
