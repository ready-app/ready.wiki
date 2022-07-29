**SECTIONS:**
* [How to give admin privileges to a User account](https://github.com/ready-app/ready/wiki/_new#debug-how-to-give-admin-privileges-to-a-user-account)


# (Debug) How to give admin privileges to a User account 

In order to access the admin page, create a new instance of the terminal that is used to run the web application, such that you have one terminal have is used to the run the server and another terminal that is free to use. Within this terminal run 

`$user = User::where('email', 'email@example.com')->first();` The only parameter that needs to be email@example.com to be changed in order to specify the user account

`$user->is_admin = true;`

`$user->save();`

After this runs, you can go back onto the webpage and go into the javascript terminal to check if the user has admin permissions

# Admin Page Functionality 

* Terms
  * Manages the terms that have been assigned to the database, and it allows the admin to create, edit and delete terms.

* Users
  * Manages the users that are within the database of the website, It will give the admin a table of all the users and their information. It would also allow the admin to add or edit a user's parameters 