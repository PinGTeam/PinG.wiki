Group Meeting Log 11/17/2016 :: 7:00pm-9:00pm at Strozier 107J

***
***Middle-Tier Progress Up-Date
     *Attendance Attribute displays how many individuals are attending an event
     *Attending checks if a user is attending or not
     *Addition to display one event per user was not working but now the Back-End got it to work
     *Send a User-ID by POST method and it switches from on to off the state of attending.
     *A route called "get attendance" was made, you send the event ID and it returns a list of all attending members. 
          *First name, Last name is how we will display the list of those attending. 
     *Middle-Tier is done implementing updates to software. Test cases will be added to Middle-Tier over the next couple 
      of weeks. 

***iOS Progress Up-Date
      *New Add Event Screen is completely done.
            *Added highlighting cells you clicked on.
            *Added animation of date picker.
            *Implemented adding event through menu.
            *Fixed refresh issue.
            *Added function to check if event on database is too old.
            *Added a variable in Share class to store location.
            *Added Logout Function.
            *Fixed event creation time bug that existed due to milliseconds in time check.
      *A screen has been made for attending view but annotation view is causing trouble involving interactions with buttons
           *Long pressing to enter a custom edit view might be the solution to approach the issue. 
      *iOS has been working on a lot of clean-up and refactoring on the application to make sure everything works nicely.

***Android Progress Up-Date
     *Create Event window is almost done.
     *Edit event window will be worked on next. 
     *Attendance and Attending will be worked on following the completion of the Create Event window.

***Something Everyone Needs to work on:
     *Unit tests
         *We should create a wiki section that includes all the different testing for each tier in the software.
     *Group Assignment SRS Document
     
***