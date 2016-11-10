> This may be out of date.

Atomar has an `Auth` singleton that handles all of the authentication in the system.

###Methods
Below are a list of available methods. You can find complete documentation on methods and their parameters by viewing the source code directly.

* `run()` - Starts up the session and performs other authentication initialization.
* `has_authentication($options = false) -> boolean` - validates the current user againts the authentication options. Here are som example $options

        // just a single string. The user must have this permission
        'access_site'

        // an array. The user only needs to validate against one of these to proceed
        array(
            'users'=>array($user1, $user2),
            'permissions'=>array('view_my_page','edit_page_settings') 
        )
* `authenticate($options = false)` - same as above except instead of returning a boolean it will call `revoke_access()`.
* `revoke_access()` -> calls the authentication failure handler or throws an exception.
* `is_super($user=false) -> boolean` - checks if the specified user or the current user is the super user.
* `has_role($role, $user=null) -> boolean` - checks if the specified user or current user has the given role
* `register($user, $password, $role_id) -> boolean` - registers a brand new user account.
* `logout($user=null)` - logs out the specified user or the current user if null.
* `login($username, $password) -> boolean` - logs the corresponding user into the system.
* `set_password($user, $new_password) -> boolean` - sets a new password for the user
* `validate_pw_reset_token($token) -> user_id` - validates the password reset token
* `destroy_pw_reset_token($user) -> boolean` - destroys the password reset token 
* `make_pw_reset_token($user) -> boolean` - creates a new password reset token and stores it in the user object
