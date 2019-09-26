## HTML
***


* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - Returns the user's profile and boards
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

### follows
* POST /api/boards/:board_id/follows - Follow a user
* DELETE /api/boards/:board_id/follows - Unfollow a user
