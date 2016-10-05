Entire Group Meeting Log 10/04/2016 :: 7:00pm-9:00pm at Strozier

***

10/4/2016 Group Meeting – Agenda:

     Reminders:
     * Meeting Log for PinG! TEXT file should be updated with wiki link to group/individual meetings.
     * Try to keep wiki meetings in the same format and document them in this TEXT file.
     https://github.com/PinGTeam/PinG/wiki/Meeting-Log-(10-2-2016)-(Richard-&-Zach)
     ^^ is a sample of the format for an individual group meeting.
     * Update the backlog to satisfy the work put into the project.
     * Commits should be made every 3-4 days by every group of pair programming.
     * Whenever committing something, try to remember to include a meaningful
     * message describing what was committed.

     Discussion:
     * Mechanical problem with calculating the radius of a coordinate for querying events.
     * For iteration 1: there should be a set distance for calculating the radius when querying events.
     * Maybe in later iterations, we could expand upon this and make the distance change
     depending on how zoomed in onto the map you are.
     * Reevaluate user stories and estimates.

     Sharing work:
     * Go around and talk about work done on the project since last meeting.
     * Discuss specific user stories that were accomplished / in-progress since last meeting.
     * Discuss any major problems/breakthroughs so far this iteration.


***

     Meeting discussion:
     
     http://janmatuschek.de/LatitudeLongitudeBoundingCoordinates discusses
     how to perform the radius calculation given a latitude and longitude thru the use of SQL queries.
     The previous link elaborates on haversine's formula but this only calculates the distance between two given points.
     Considering we are looking for a range of latitudes and longitudes it would make more sense to use a function that
     will give us all the events in a given distance.
     Therefore, we came to the conclusion that for iteration 1, we will calculate the radius of events
     on the front end level prior to querying by evaluating the zoom distance of the screen 

In conclusion:
For iteration 1 there will be no set limit on the screen's zoom level. (i.e.: the user can zoom in/out as much as desired)
And the distance for querying nearby events will be based off how zoomed in the map is.


***

The group also discussed different themes for the map view and concluded with the following interface:
![https://github.com/PinGTeam/PinG/blob/master/ping%20screens.png](https://github.com/PinGTeam/PinG/blob/master/ping%20screens.png)

Additionally, we discussed the syntax for the back-end stored procedure that queries the events in a given coordinate plane.

     GetEventInArea(beginLatitude, beginLongitude, endLatitude, endLongitude)

***
As we discussed our progress on PinG, we realized we had an issue with our methods of implementation. 

Problem: given the constraints of the database being located on FSU's dbsrv2.cs.fsu.edu, we must be logged into either linprog or websrv2 in order to call the stored procedures located on the MySQL database. This presented issues with our previous plan because we were going to use Flask as a middle tier layer. Systems group will be contacted tomorrow to see if Flask is still a potential option. However, in the case that we cannot use flask, we agreed on using implicit PHP scripts and host them on FSU's websrv2 for the middle-tier in order to properly communicate with the back-end and front-end.

Edit: Upon encountering this issue, Yu Wang, the head of systems group, was contacted to see if it would be possible to connect to dbsrv2 through an external source other than linprog or the webserver. And the answer was no, we cannot. However, he said that there is in fact a python 2.7 interpreter on the webserver. So we will see if there is a possibility to run flask on the webserver!!

***

The team is now on the same page and knowledgeable in every area
due to efficient communication regarding all aspects of the project.

Each group will continue to work on their portion of the project
until our next meeting on Thursday.

Link to GUI Icons for Front-End Interface:
[https://github.com/PinGTeam/PinG/tree/master/GUI](https://github.com/PinGTeam/PinG/tree/master/GUI)