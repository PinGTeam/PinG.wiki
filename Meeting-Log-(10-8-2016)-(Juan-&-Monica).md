**Individual Group Meeting Log 10/08/2016 :: 1:30-5:00pm

Involving Juan Alfaro and Monica Lambrano in regards to developing the middle tier for iteration 1.

***

Pair-Programming 10/08/2016 1:30-5:00 (Juan and Monica)

Monica and Juan would research on each of their computers and for coding they used Monica's computer. Juan managed to establish a connection to the database and set up the JSON formatting for inputted events, and Monica managed to call stored procedures from the database in the middle tier using python. 

***

**Completed Tasks on 10/08/2016:**

     * Connected to the database.
           * We connected to our digitalocean server.
     * Calling stored procedures was a challenge because SQLAlchemy does not provide a generalized way at accessing some DBAPI functions.
     * We had to use a raw connection to the database to be able to call stored procedures.     
     * Added elements to the tables by calling the stored procedures to ensure it worked.
     * Set up HTTP Get and Post methods for the following actions:
           * Get all events()
           * Get near events(topLat,topLon,botLat,botLon)
           * Insert User(userName,firstName,lastName)
           * Insert Event(userID,eventName,latitude,longitude,time,description)
     * Settled on GeoJSON for sending and receiving events. 
           * Events will be received as a GeoJSON Features with a point geometry and a list of properties to represent the event's attributes. 
           * The lists of events will be sent as a GeoJSON FeatureCollection of Features like the one described above. Examples of these formats will be given below.

***

**Example GeoJSON FeatureCollection( return of Get all events() ):**

{"features": [{"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"description": "This is a test event", "eventName": "Party_at_Juans_House", "time": "2016-10-08 16:37:00", "userID": 1}, "type": "Feature"}], "type": "FeatureCollection"}

**Example GeoJSON Feature( expected input for Input Event() ):**

{"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"description": "This is a test event", "eventName": "Party_at_Juans_House", "time": "2016-10-08 16:37:00", "userID": 1}, "type": "Feature"}

***

In conclusion:

* We might have to use raw connections to the database in order to call stored procedures.

* We are going to use GeoJSON objects for transmitting events from client to server

* We are almost done with the middle tier, we just have to set it up on a web server so IOS and Android apps can call HTTP methods



[GeoJSON Reference](http://geojson.org/geojson-spec.html)

The sprint backlog will be updated to show the work done in this meeting.
[The sprint backlog will be updated to show the work done in this meeting.](https://github.com/PinGTeam/PinG/tree/master/backlogs)
