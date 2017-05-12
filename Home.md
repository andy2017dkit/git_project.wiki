Welcome to the git_project wiki!
This wiki contains additional development information and links for my fourth year project Pill-Aware  . For all code-related documentation, please refer to the bundled documentation in repository or download.link to project [mahara](https://mahara.dkit.ie/view/view.php?t=sNqRaFX1MCKzu7nb3tv8)

**Application Frontend**

The applications frontend for configuration is built using Bootstrap, HTML5, CSS and JavaScript. 
The notification is built using android studio.

**Application Backend**

The backend of the application is built using PHP, on a Linux Ubuntu server. This is to be hosted with Amazon Web Services launching E2 instance with a MySQL database


**Repository explained**

[cron](https://github.com/andy2017dkit/git_project/tree/master/cron)

This is the latest configuration screen,using php as a backend.Trying to implement a cron job to alert the user to take a pill every day at a certain time.
At the moment its sending an email but it the coming weeks this will be altered to send a notification


[configuration screen](https://github.com/andy2017dkit/git_project/tree/master/Configuration%20screens)
Contains first iteration of front end configuration screens with drag and drop carousel

[newconfiguration_design](https://github.com/andy2017dkit/git_project/tree/master/newconfiguration_design)

Contains configuration page where i attempt get the timepicker integrated with a new design

[experimental](https://github.com/andy2017dkit/git_project/tree/master/experimental)

in here are elements of the app that i have been working on that may not make it into the final app
included in here are:

notify- a sample html5 notification


lisghtslider/master- configuration page in which i was trying to utilize the kendo date/time picker with a notification


getSampleData -retrieving data from a sqldatabase and loading in an android app

androidNotification experimental notification with buttons.

**Useful sites and tutorials  **


Bootstrap (https://www.youtube.com/watch?v=gqOEoUR5RHg)

Possible date/time picker 
http://demos.telerik.com/kendo-ui/datepicker/api

Good explanation of Cron  
http://stackoverflow.com/questions/18737407/how-to-create-cron-job-using-php  

info on websockets  
http://stackoverflow.com/questions/31035467/push-notification-is-websocket-mandatory
http://www.abrandao.com/2013/06/websockets-html5-php/


How to build a notification
http://www.vogella.com/tutorials/AndroidNotifications/article.html

Pulling data from a database Android
http://www.geeks.gallery/retrieve-data-from-mysql-database-using-php-and-displaying-it-by-tableview-in-android/