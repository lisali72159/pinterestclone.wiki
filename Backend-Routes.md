## HTML
***


* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users/:id - Returns the current user's profile and boards
* GET /api/users/:id - Returns another user's profile and boards
* POST /api/users - Sign up

### session
* POST /api/session - Log in
* DELETE /api/session - Log out

### boards
* GET /api/boards/:id - Return a board
* POST /api/boards - Create a board
* PATCH /api/boards/:id - Edit a board
* DELETE /api/boards/:id - Remove a board

### pins
* GET /api/pins/:id - Return a pin
* POST /api/pins - Create a pin
* DELETE /api/pins/:id - Remove a pin
* PATCH /api/pins/:id - Edit a pin


### follows
* POST /api/users/follows - Follow a user
* DELETE /api/users/follows - Unfollow a user
* POST /api/boards/follows - Follow a board
* DELETE /api/boards/follows - Unfollow a board

