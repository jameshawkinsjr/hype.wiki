## Frontend Routes and Components

* **`Root`**
  * **`App`**
    * **`NavBar`**
    * < Main component rendered here (see below) >

--------

The following routes will render their respective components below the `NavBar`:

#### `/` 

* `LandingPage`
* `Footer`

#### `/login`

 * `SessionForm`

#### `/signup`

 * `SessionForm`

#### `/chatrooms/:chatroomId`

 * `ChatroomIndex`
   * `ChatroomItem`
 * `ChatroomShow`

#### `/chatrooms/:chatroom_id/users`

 * `ChatroomIndex`
   * `ChatroomIndexItem`
 * `ChatroomShow`
 * `UsersIndex`
   * `UsersIndexItem`

#### `/chatrooms/:chatroom_id/user/:userId`

 * `ChatroomIndex`
   * `ChatroomItem`
 * `ChatroomShow`
 * `UserShow`

#### `/chatrooms/:chatroom_id/user/:userId/edit`

 * `EditUserForm`