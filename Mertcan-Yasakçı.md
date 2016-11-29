# Milestone 5
On the settings page, I handled the relation between USERS table and LOST table. Users can add and remove lost items for themselves. They don't need to enter their usernames.
* A user do not need to enter his username. Delete user directly deletes the current user.
* Update user, only updates the current user's information.
* A user can search other users by their usernames.

* Create item, creates an item for current user.
* Update item, updates the item selected with radio button.
* Delete item, deletes the selected item(s).
![](http://i.imgur.com/o6hozx4.png)
* Always shows sthe current items
![](http://i.imgur.com/F5Nicjo.png)
* To update informations of item first select it, then enter new information
![](http://i.imgur.com/RUHVo5g.png)
* Updated item appears as last item
![](http://i.imgur.com/YxXUDCa.png)
* To delete select item. You can choose multiple items to delete.
![](http://i.imgur.com/zsD8GiA.png)
* Deleted items removed from the database
![](http://i.imgur.com/xdKAV90.png)

* Note: CRUD for USERS table are already implemented for Milestone 4. In Milestone 5, I changed some parts to not to ask user to enter username for deleting and updating. However, search and create functions still needs username because otherwise it is not logical.

***

# Milestone 4
* INSERT INTO operation implemented in [sign up page](http://itucsdb1615.mybluemix.net/signup). In this page, a new user is created with supplied informations. After a succesful submit, page redirects user to [profile page](http://itucsdb1615.mybluemix.net/profile).
![Sign up page](http://i.imgur.com/ABPBWT0.png)

* DELETE, UPDATE and SELECT operations are implemented in [settings page](http://itucsdb1615.mybluemix.net/settings). In this page, one can delete or search an user by its username and update an existing user's informations except its username. After a succesful submit, search operation shows the information about searched user except its password.
![settings page](http://i.imgur.com/qObEAi3.png)

***

# Milestone 2
* Sign up page
![Sign up page](http://i.imgur.com/105E7wg.png)

* First version of home page
![home page](http://i.imgur.com/xbIPHtk.png)