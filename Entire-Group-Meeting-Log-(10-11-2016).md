Entire Group Meeting Log 10/11/2016 :: 7:00pm-9:00pm at Strozier 107J

***

10/11/2016 Group Meeting – Agenda:

     Reminders:
     - HW 2 Round 1 feedback on team members (10/12), tomorrow
     - Midterm (10/14), this Friday, study slides
     - HW 2 Round 1 Revisions (due 10/19)
     - Milestone 3 (due 10/19)

     - By next Wednesday we must have a fully functioning application, we have to reschedule our meeting time with Andrew  
       for Tuesday at around 7PM. 


     Discussion:
     * The first thing we did was we presented our progress amongst each other.
     * Jorge and Arthur presented a login screen that prompts the user for log in information. The map displays a set map     
       area around the user. The user can also drop a pin with the information of their event and if they were to drop   
       another pin the previous pin is removed. Currently the middle tier has not been deployed on the web-server yet but it   
       has been implemented. The map updates whenever the user moves or every 10 seconds. All front end android development     
       has been basically been completed for iteration 1. 
     * Juan and Monica got 4 methods working, get_all_events, get_near_events, insert_user, insert_event. For add user we're   
       going to use a POST method. For get_near_events we're going to use a GET method to pass information through the URL. 
       Juan has a GET method for near_events that will take in 4 parameters. 2 pairs of longitude and latitude, one for     
       bottom of area and one for bottom of area. Right now its getting all the fields separately but later it will get a
       single geoJSON event.
     * Richard and Zach created 2 tables for events and users to store the information. All information will be stored in
       the tables using stored procedures to pull and push data to the database. The middle tier will also call these stored  
       procedures. InsertUser(), InsertEvent(), and GetEvents() are all the stored procedures implemented. Richard just 
       added triggers to put constraints on latitude and longitude. We also developed unit test cases that run through the 
       myTAP framework to test out InsertUser() and InsertEvent(). This weekend we're going to add GetEvents() unit tests,
       and see if everything works.  
     * Koji and Jordan have a very nice clean looking beautiful login screen. A basic prototype has been implemented. 
       Zach says he prefer Username and Password only. Whats going to be implemented next is passing this information on
       screen to the next view controller(map). Everything is stored but not passed to next view. The iPhone will request
       permission for GPS location. A refresh button is mostly functional. The map re-centers and shrinks down the map to a     
       2 mile view. The map is not locked on this version. All testing has been done on the simulator, so only simulated  
       locations have been tested. There is only double tap to zoom because simulator doesn't have pinch zone.
       Add Ping button currently crashes the application but it is being worked on currently. Backbone for refresh is
       implemented. A Ping class was made to store all proper information pertaining to the user/events. A dictionary of 
       Pings adds information to the database and draws from it. A warning pops up to let the user know that a previous
       Ping will be deleted after a new one gets created. 

     Current Issues:
     *Juan has a current error message called "502 Bad Gateway". 
     *Zach recommends giving the permission 755 and or changing the group user to fix the issue. 
     *Koji and Jordan's app crashes when you use the Ping button. 
     *When Jorge switches the application to landscape the Ping disappears but he knows the solution. 


    After this point we continued to work on Milestone 3 together. 

***