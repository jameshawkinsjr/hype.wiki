## Backend Routes

### HTML
* **`GET /` `StaticPagesController#root`**

## API Endpoints
### `users`
* **`GET /api/users`**
   * Returns id, full_name, email of each User for User Lookup
* **`POST /api/users`**
   * New user sign up

### `session`
* **`POST /api/session`**
   * Log in
* **`DELETE /api/session`**
   * Log out

### `chatrooms`
* **`GET /api/chatrooms`**
   * Returns relevant chatrooms (filtered by data/params)
* **`GET /api/chatrooms/:id`**
   * Returns details about an individual chatroom

### `messages`
* **`GET /api/chatrooms/:chatroom_id/messages`**
   * Returns all of the messages for a specific chatroom
* **`POST /api/chatrooms/:chatroom_id/messages`**
   * Adds message to chatroom
* **`GET /api/messages/:id`**
   * Returns details about a specific message
* **`PATCH /api/messages/:id`**
   * Edits a specific message
* **`DELETE /api/messages/:id`**
   * Deletes message from chatroom

### `stars`
* **`POST /api/messages/:message_id/stars`**
   * Star a message
* **`POST /api/chatrooms/:chatroom_id/stars`**
   * Star a chatroom
* **`DELETE /api/stars/:id`**
   * Remove a star from a chatroom or message

### `pinnedMessages`
* **`POST /api/chatrooms/:chatroom_id/messages/:message_id/stars`**
   * Pins a message to a chatroom
* **`DELETE /api/chatrooms/:chatroom_id/messages/:message_id/stars/:id`**
   * Remove a pinned message from a chatroom

### `reactions`
* **`POST /api/messages/:message_id/reactions`**
   * Adds a reaction to a message
* **`DELETE /api/stars/:id`**
   * Removes a reaction from a message

##### Note: `stars`, `pinnedMessages`, and `reactions` don't have their own `GET` routes as this information is returned through the api calls for `users`, `chatrooms`, and `messages`, respectively. This can be seen in the [Sample State](https://github.com/jameshawkinsjr/hype/wiki/Sample-State)