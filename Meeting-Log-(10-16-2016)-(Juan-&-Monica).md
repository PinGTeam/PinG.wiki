**Individual Group Meeting Log 10/16/2016 :: 11:30am - 3:00pm

Involving Juan Alfaro and Monica Lambrano in regards to developing the middle tier for iteration 1.

***

Pair-Programming 10/16/2016 11:30am - 3:00pm (Juan and Monica)

Monica and Juan researched about unit testing with flask and developed a base python program for testing as well as a couple tests to get started. 

***

**Completed Tasks on 10/16/2016:**

     * Created a base program (test_requestmngr.py) to test application
           * This program executes tests and manages successes and failures
     * Created a new database (test_middle) to do testing
           * PROBLEM: No store procedures for the test_middle database. Need to find solution
     * Created a series of tests   
           * Test with empty database [EmptyDatabaseTestCase]
           * Test with non empty database [NonemptyDatabaseTestCase]
***

In conclusion:

* We need to figure out if we want to copy store procedure to test_middle database, backup and use ping database for testing, or use a different method.

* The base for testing is implemented. We need to come up with more test cases and build a script to integrate into the main testing procedure for delivery of Milestone 3.


[The sprint backlog will be updated to show the work done in this meeting.](https://github.com/PinGTeam/PinG/tree/master/backlogs)
