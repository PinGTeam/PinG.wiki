
Entire Group Meeting Log 10/3/2016 :: 7:00pm-9:00pm at Strozier 107H

***

11/3/2016 Group Meeting – Agenda:


     Meeting To-Dos:
     - Milestone 4 (due 11/9)
***

     Discussion:

     Android: Speaker - Jorge

     -Currently having issues using the button after pressing markers within the annotation view. 
     -Still need JSON parsing in able to be able to place all the pings on the map.
     
     iOS: Speaker - Koji

     -Just finished implementing the user page officially. Waiting on the JSON parsing as well as the cleaned up back end for displaying the events within the radius of the user, as to not overload the server. 

     Backend: Speaker - Richard

     -Plans on implementing JSON parsing soon. Not a lot else needed for backend. 'Ought to be done by this weekend according to him.


     Design Discussion:

     -When displaying events in the app, we should implement it so the First and Last name of the User who created the event is visible to everyone looking at the annotation. Not the username.
     -Instead of the front-ends sending in the top right and bottom left corners, Android and iOS only have to send in the center point of the user, the back end will then determine which events will be visible to the user based off their current location. This makes the jobs for the front-end a lot easier. 
     -Still need both front ends to add Event editing functionality. The edit event functionality is going to be a separate call, not addevent, that way we can not overcomplicate addevent while still having an easy way of maintaining the unique event ID.



***