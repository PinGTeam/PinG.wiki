**Entire Group Meeting Log 11/10/2016 :: 7:00pm-9:00pm at Strozier 107H**

***

**11/10/2016 Group Meeting – Agenda:**

***

**Current Issues for Android:**

     - Need to blur out password.
     - Need to be able to call GetEvents() from middle tier.
       -> Need to create a class to store event data.
       -> Need to find library to parse json objects to create pings on map.
     - On event creation screen, add clocks to select given times.
     - Need to implement edit event screen.
       -> Will route user to new screen when they attempt to edit their event.
     - Need button at top left of map toolbar to access user profile screen.
       -> Create user profile screen.

***

**Current Issues for IOS:**

     - Need to slightly redesign UI event pins.
     - Bits and pieces of code needs to be refactored.
     - Need a default zoom level to be implemented for the map.
     - Need to be able to retrieve date and time from the event and format it into a native iOS date object.
     - Need to implement event editing.
     - Need to switch login/password to new login protocol.

***

**Discussion:**
     * Arthur and Jordan will switch teams because the IOS team needs Arthur's Mac to finish the IOS client.

     * Need to add event attending system.

     * We need to decide on an official color scheme between the two platforms.
          -> light blue / white / ocean turqouise
     * We need to develop a design for the attending system.
       -> Need to add attending option on events.
          -> Add an attending count.
          -> Add a list of all users attending.
     * Polish up the rest of the app.
     * Enhance visual look of GUI.

     * Design for event editing and creation: 
       - Tapping on a ping on the map will bring up a small details window.
       - Clicking on the details window will do one of two things:
          -> If you're the person who made the event, it will edit the event
          -> If you're a person who is interested in the event,
             it will bring up additional details on the event.

        ^^ The 'edit events' & 'view event details' screen should be almost identical looking.

**Richard's Idea:**
We should have different codes on the event screen such as -1 or > 0 in order to specify if an event will be edited or viewed for additional details.

***

**Deadlines / Reminders:**
   
     * Tuesday November 15th : Clean up / Wrap up last iteration of project.
       -> The back end will finalize attending system by this time.

     * Thursday November 17th: The front-end must start wrapping up the attending system.

     * Monday November 21st: Finalize the entire attending system  (TWO WEEKS!!!!)

     * Milestone 5 (due 11/30) THREE WEEKS!!!!
 
     * SRS Document (due 12/08) FOUR WEEKS!!!!

***

**The sprint backlog will be updated accordingly.**