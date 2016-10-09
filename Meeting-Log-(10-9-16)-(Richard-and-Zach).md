**Individual Group Meeting Log 10/09/2016 :: 4:00-6:30**

Involving Richard Hamm and Zach Sirotto in regards to developing the database for iteration 1.

***

**Agenda:**

     * Constraints need to be added to event tables.
       -> Restrictions on longitude: -180 -> +180
       -> Restrictions on latitude: -90 -> +90
     * Need makefile that runs a bash script, which will then call MyTAP unit tests.
     * Setup user environment for test user to be able to efficiently run unit tests.
     * Develop MyTAP test cases.
     * Create mysql dump of database to create test database.

***

**MyTAP 0.0.3 :** 'MyTAP is a unit testing framework for MySQL 5.x written using fuctions and procedures. It includes a collection of TAP-emitting assertion functions, as well as the ability to integrate with other TAP-emitting test frameworks.'

**Completed Tasks on 10/09/2016:**

     * Fixed up stored procedure for GetEvents()
     * Tested it manually.
     * Created unit tests for testing InsertUser(). Still working on InsertEvent() and GetEvents().
     * Due to the possibility of future design changes, the unit tests will be ran on the `test` database in order
       to not interfere with real-time transactions being done on the `ping` database/system.
     * Created a script that runs automatically every week in order to perform a MySQL dump of `ping` database for repopulating the test database with up-to-date data.
     

To ensure reliable unit tests, we must be updating the test database automatically on a weekly basis with a SQL dump of the actual database. This prevents important database data from potentially getting corrupted, while being able to accurately unit test the stored procedures and functions present on the database.

We still need to add constraints on the Event table. We will do this next meeting.

***
