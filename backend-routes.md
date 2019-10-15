# Backend Routes

## HTML
* `GET / StaticPagesController #root`

## API Endpoints

### `users`
* `POST /api/users` - createa  new user

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `collections`
* `GET /api/collections` - returns list of collections
* `POST /api/collections` - creates a new collection
* `GET  /api/collections/:id` - returns a single collection
* `PATCH /api/collections/:id` - edit a collection
* `DELETE /api/collections/:id` - delete a collection

### `boards`
* `GET /api/collections/:collection_id/boards` - returns all user boards **& children**
* `POST /api/collections/:collection_id/boards` - creates a new board
* `GET /api/boards/:id` - retrieve a specific board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - delete a board

### `board_columns`
* `GET /api/boards/:board_id/board_columns` - returns all board columns for a specific board
* `POST /api/boards/:board_id/board_columns` - create a new column for specific board
* `GET /api/board_columns/:id` - retrieve a specific board column
* `PATCH /api/board_columns/:id` - edit a specific board column
* `DELETE /api/board_columns/:id` - delete a specific board column

### `cards`
* `GET /api/cards` - retrieve all cards with due dates for the current user
* `GET /api/cards/:id` - retrieve a specific card
* `PATCH /api/cards/:id` - edit a specific card
* `DELETE /api/cards/:id` - delete a specific card
* `POST  /api/board_columns/:board_column_id/cards` - create a card for a given board column

### `tags`
* `POST /api/cards/:card_id/tags` - add a tag to a card
* `GET /api/tags/:id` - retrieve a specific tag
* `DELETE /api/tags/:id` - delete a specific tag

### `comments`
* `GET /api/cards/:card_id/comments` - retrieve all comments for a card
* `POST /api/cards/:card_id/comments` - post a comments to a card
* `GET  /api/comments/:id` - retrieve a specific comment
* `PATCH  /api/comments/:id` - edit a specific comment
* `DELETE /api/comments/:id` - delete a specific comment

### `members`
* `DELETE /api/collections/:id/remove_member` - removes a member from collection
* `POST /api/collections/:id/add_member` - adds a member to collection
