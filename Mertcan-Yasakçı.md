# Milestone 4
* INSERT INTO operation implemented in [sign up page](http://itucsdb1615.mybluemix.net/signup). In this page, a new user is created with supplied informations. 


`"""INSERT INTO USERS (NAME, USERNAME, MAIL, PASSWORD) VALUES ('%s', '%s', '%s', '%s')""" %(nameSurname,username,email,password)`
![Sign up page](http://i.imgur.com/ABPBWT0.png)
* DELETE, UPDATE and SELECT operations are implemented in [settings page](http://itucsdb1615.mybluemix.net/settings). In this page, one can delete or search an user by its username and update an existing user's informations except its username. 

`"""DELETE FROM USERS WHERE ( USERNAME='%s' )""" %(username)` 

`"""UPDATE USERS SET NAME='%s', MAIL='%s', PASSWORD='%s' WHERE (USERNAME='%s')""" %(nameSurname, email, password, username)` 

`"""SELECT * FROM USERS WHERE ( USERNAME='%s' )""" %(username)` 
![settings page](http://i.imgur.com/qObEAi3.png)

***

# Milestone 2
* Sign up page
![Sign up page](http://i.imgur.com/105E7wg.png)
* First version of home page
![home page](http://i.imgur.com/xbIPHtk.png)