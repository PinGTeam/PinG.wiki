**Individual Group Meeting Log 10/02/2016 :: 12:00-2:30**

Involving Richard Hamm and Zach Sirotto in regards to developing the database for iteration 1.

***

Pair-Programming 10/2/2016 12:00-2:30 (Richard and Zach)

Richard typed the queries and the database schema, with Zach assisting and committing code to the DB.

***

**Completed Tasks on 10/02/2016:**

     Created 'users' table and 'events' table.
     Created store procedures for:
          Inserting users into the database.
          Inserting an event into the database.
     Performed tests on store procedures to ensure proper functionality.

**Stored procedures and create table statements have been committed to the 'Source Code/Database' directory in GIT master branch:**
[https://github.com/PinGTeam/PinG/tree/master/Source-Code/Database/Iteration1](https://github.com/PinGTeam/PinG/tree/master/Source-Code/Database/Iteration1)

***

**The syntax for calling the stored procedures are as follows:**

     InsertUser(userName, firstName, lastName)
     InsertEvent(userID, EventName, Latitude, Longitude, Date/Time, Description)

**Note:** for iteration 1, passwords will not be stored in the database.

**Note for IOS and Android Programmers:**
When a user logins in, the userID must be stored in a local variable to be used when querying the database (i.e., creating an event).

***

* Next group meeting on Tuesday we must discuss as a mechanical problem:
     How to calculate the radius of events when retrieving queries of nearby events on the map.

A lot of communication is necessary, especially between the middle tier programmers, in order for us all to be on the same page to make all the code compatible with one-another.

* For iteration 1: there should be a set distance for calculating the radius when querying events.
* Maybe in later iterations, we could expand upon this and make the distance change depending on how zoomed in onto the map you are. 

***

The sprint backlog will be updated to show the work done in this meeting.
[https://docs.google.com/spreadsheets/d/1_V5KYlxxZzFJKy9qB84Ts0xWtTFlTTzX9_jYfRNmAxE/edit?ts=57eda5d7#gid=0](https://docs.google.com/spreadsheets/d/1_V5KYlxxZzFJKy9qB84Ts0xWtTFlTTzX9_jYfRNmAxE/edit?ts=57eda5d7#gid=0)