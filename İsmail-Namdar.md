# Milestone 5

Before the explanation of my work. In order to login the site, we can use either the user @namdar (email is "namdar@yahoo.com" and password is "deneme") or @mcanyasakci (email is "yasakci@itu.edu.tr" and password is "leblebi").

_Image 1_

![Profile Page UI](http://i.hizliresim.com/5L8Xvd.png)

As shown in the image 1 profile page gathers all the necessary data for logged in user such as lectures, user info, branches, hot titles and posts. All the posts come from FEED table which represents the timeline of a user.

In the top middle of the page there is a "Send a Post" method which will insert the data to POST table and post's id to FEED table. 

FEED table will be meaningful when people can follow each other. With this property, FEED table also connects the others' post to user so that, user can see not only his/her own post but also followed persons' post.

Also, in the hot titles section, user can create a new title.

_Image 2_

![Post Configuration](http://i.hizliresim.com/77odnP.png)

This image (image 2) represents the post's all data. If user presses the blue button on image 1, he/she will be directed to this page. This page will print all the datas for pressed post. There are 2 implemented methods here: delete and update.

If user wants to search a specific post he/she needs to go to search.html by pressing search icon which located top left corner in the 'navbar'.

_Image 3_

![Search](http://i.hizliresim.com/o0ApMq.png)

This page is search.html. If the given content matches any post it will printed in here otherwise "Post is not found." message will printed.

_Image 4_

![beeHive is awesome](http://i.hizliresim.com/Pn5Njb.png)

If user clicks the "beeHive is awesome" link in the image 1, he/she will be directed to this page (image 4). This page contains posts and title's information. Again user can post here by clicking "Send a Post" button. Post will be created and will inserted to POST table. However, post's id will insert both FEED and HOTTITLECAST table which that table casts HOTTITLEID with POSTID. Also here user can update or delete the title. 
Creating title is mentioned in the below of image 1.

_Image 5_

![image5](http://i.hizliresim.com/R1J4v6.png)

As mentioned above, creating post under the hot titles will also created and inserted to FEED table. Image 5 shows the profile page. Created posts ("Post number 1" and "Post number 2") will also show up in timeline.

Title Update is shown in the image 6 and image 7

_Image 6_
_Normal version_
![Normal version](http://i.hizliresim.com/6rZEWP.png)
_Updated version_
_Image 6_

![Updated version](http://i.hizliresim.com/jX4abr.png)
 
# Milestone 4

INSERT method implemented in this page, user can post what ever they want by pressing _"Send a post"_ button

![](http://i.hizliresim.com/A3RdLq.png)

UPDATE, DELETE and SELECT methods implemented in this page which represents the post's configuration. Users can come to this page by pressing the "Post Settings" button in the profile page. Post entity is not dynamic at this moment. Meaning, we can only update or delete one post which is implemented in _"server.py"_. Search method compares with given content to all the posts in the table. If any post found, it will be printed to the bottom of the page for now.

Example input: 
  * We can create post in profile_page, content can be anything but it will push the variables only for one implemented user which is "mcanyasakci" at this moment. So, it is not dynamic.
  * Delete and update method only applies for certain post at this moment which this post's content's "Lorem ipsum". Again it is not dynamic right now.
  * However, we can search any post by giving its content. We can check here wheter our post is in the table or not

![](http://i.hizliresim.com/znP734.png)

# Milestone 2

![](http://i.hizliresim.com/Mk3p1N.png)

![](http://i.hizliresim.com/Y47kV6.png)
