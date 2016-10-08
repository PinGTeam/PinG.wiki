Entire Group Meeting Log 10/06/2016 :: 7:00pm-9:00pm at Strozier

***

10/6/2016 Group Meeting – Agenda:

     Reminders:
     - HW 2 Round 1 feedback on team members (10/12)
     - Midterm (10/14)
     - HW 2 Round 2 (due 10/19)
     - Milestone 3 (due 10/19)

     - Considering milestone 3 is due the 19th and we have a good amount of things due before then, we must finish the source code ASAP, so we can start unit testing and finishing up milestone 3.

     Discussion:
     * Discuss spike solutions: http://www.extremeprogramming.org/map/project.html
     * Must create automated unit tests not just for IOS and Android, but also for the DB and the middle-tier.
     * The school's dbsrv2 database server does not allow remote access to the server in order to provide better security.
     * Because of this, we signed up for a student pack through github in order to get credit to digitalstorm.com so we could host our own linux server.
     * Having our own server will allow us to create a well developed middle-tier layer in order to properly communicate between the back-end and front-end.
     * Having our own server also provides us the ability to remotely connect to the database. 

     * We need to setup SSH keys for our github group so we can connect via command line and print the text-based git log.
     * We need to also keep in mind that when we start editing code, we must create a separate branch on GIT to edit code that is not yet finalized. Only after the code is finished should it be committed to the master branch.
     i.e.: We will need separate branches for the middle-tier, DB, IOS, and Android portions of the project.
     * If you perform any changes to source code, please commit them to a seperate branch and don't just keep them local on your computer.
     -> This is necessary in order to satisfy our commit quota. We should be committing all changes so everything gets logged.

      Helpful links:

      https://raymii.org/s/tutorials/Shared_Git_repository_via_ssh_for_multiple_users.html (for setting up GIT ssh for multiple users)
      https://coderwall.com/p/euwpig/a-better-git-log (helpful for creating git log)

     Sharing work:
     * Go around and talk about work done on the project since last meeting.
     * Discuss specific user stories that were accomplished / in-progress since last meeting.
     * Discuss any major problems/breakthroughs so far this iteration.

***
     Meeting discussion:  
     * The MySQL database and Flask was successfully setup/installed on the Ubuntu server.
     * We began by reading through milestone3 starting with what the archive should contain.  
     * We discussed how to make our code compile in a make file. 
     * The group discussion moved to discuss how pinned events will display on the map for iteration 1.
     * We need to find a way to grab all the events from the flask and display them on the map.
     * The latitudes and longitudes retrieved from the Flask will find the location on the map.
     * In iteration 1 all events in the Flask database will be displayed on the map.
     * In iteration 2 only events within a general vicinity of the user will be displayed on the map.


We also drew a diagram to portray our idea of how we will calculate the search area on the map. 

[https://files.slack.com/files-tmb/T2CNU43KK-F2LF2MBRQ-1dc8435c8d/iteration_2_stored_procedure_for_fetching_coordinates_720.png](https://files.slack.com/files-tmb/T2CNU43KK-F2LF2MBRQ-1dc8435c8d/iteration_2_stored_procedure_for_fetching_coordinates_720.png))

***



Each group will continue to work on their portion of the project until our next meeting on Tuesday which we will then focus more on the documentation for Milestone 3.

