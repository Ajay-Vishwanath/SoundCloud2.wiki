# Frontend Routes

## Top-Level-Organization
* `Root`
   * `App`
     * `Nav Bar`
     * `Main`
     * `Footer`

***

## Main
### Splash/Login/SignUp
* `/`
   * `Splash`
   * `SongIndex`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`

### Users
* `/users/:id`
  * `UserShow`
* `/users/:id/songs`
  * `UserSongIndex`
    * `UserSongIndexItem`

### Songs
* `/songs/:id`
   * `SongShow`
    * `CommentContainer`
      * `CommentsIndex`
      * `CommentsForm`

### Misc
* `/upload`
    * `SongForm`
* `/stream`
    * `UsersFollowingSongIndex`

