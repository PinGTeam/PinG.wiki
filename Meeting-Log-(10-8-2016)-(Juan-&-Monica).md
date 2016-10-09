**Individual Group Meeting Log 10/08/2016 :: 1:30-5:00pm

Involving Juan Alfaro and Monica Lambrano in regards to developing the middle tier for iteration 1.

***

Pair-Programming 10/08/2016 1:30-5:00 (Juan and Monica)

Monica and Juan would research on each of their computers and for coding they used Monica's computer. Juan managed to establish a connection to the database and set up the JSON formatting for inputted events, and Monica managed to call stored procedures from the database in the middle tier using python. 

***

**Completed Tasks on 10/08/2016:**

     * Connected to the database.
          We connected to our digitalocean server.
     * Calling stored procedures was a challenge because SQLAlchemy does not provide a generalized way at accessing some DBAPI functions.
     * We had to use a raw connection to the database to be able to call stored procedures.     
     * Added elements to the tables by calling the stored procedures to ensure it worked.
     * Set up HTTP Get and Post methods for the following actions:
           * Get all events()
           * Get near events(topLat,topLon,botLat,botLon)
           * Insert User(userName,firstName,lastName)
           * Insert Event(lat,lonfirstName,lastName)
     * blah



In conclusion:

* We might have to use raw connections to the database in order to call stored procedures.

* blah


The sprint backlog will be updated to show the work done in this meeting.
[https://github.com/PinGTeam/PinG/tree/master/backlogs](https://github.com/PinGTeam/PinG/tree/master/backlogs)
