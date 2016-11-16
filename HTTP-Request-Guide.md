Hello

So

You need to go to this IP

162.243.15.139

The following are the methods available:
***
     162.243.15.139/getallevents -- GET METHOD
         RE-ENABLED to return all the events in the database, not just the active ones

     
     162.243.15.139/getnearevents?longitude=-84.294988&latitude=30.44161&userID=1 -- GET METHOD (latitude and longitude are the position of user)
        example output:
        {"features": [{"geometry": {"coordinates": [-84.299248, 30.441011], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "Big95Sid, xd", "endTime": "2016-11-16 14:11:10", "eventID": 47, "eventName": "Melee?", "firstName": "Arthur", "lastName": "KAPPA", "startTime": "2016-11-16 00:30:10", "userID": 29}, "type": "Feature"}, {"geometry": {"coordinates": [-84.299101, 30.446051], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "Meeting with the Crew", "endTime": "2016-11-16 02:00:58", "eventID": 44, "eventName": "Don't be late or else you get fired", "firstName": "Koji", "lastName": "Harlow", "startTime": "2016-11-16 00:00:58", "userID": 15}, "type": "Feature"}, {"geometry": {"coordinates": [-84.299101, 30.446051], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "help", "endTime": "2016-11-17 21:20:21", "eventID": 43, "eventName": "plox", "firstName": "Koji", "lastName": "Harlow", "startTime": "2016-11-16 23:00:21", "userID": 15}, "type": "Feature"}, {"geometry": {"coordinates": [-84.299101, 30.446051], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "more taco ", "endTime": "2016-11-16 01:58:21", "eventID": 49, "eventName": "Taco Sequel", "firstName": "Arthur", "lastName": "KAPPA", "startTime": "2016-11-16 00:58:21", "userID": 29}, "type": "Feature"}, {"geometry": {"coordinates": [-84.299101, 30.446051], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "Tacos", "endTime": "2016-11-17 00:49:00", "eventID": 48, "eventName": "Free tacos", "firstName": "Monica", "lastName": "Lamb", "startTime": "2016-11-17 00:48:00", "userID": 34}, "type": "Feature"}, {"geometry": {"coordinates": [-84.281616, 30.433243], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "descriptasd", "endTime": "2018-10-10 10:20:20", "eventID": 10, "eventName": "jonnyspary", "firstName": "userFirst1", "lastName": "userLast1", "startTime": "2018-10-10 02:20:20", "userID": 1}, "type": "Feature"}, {"geometry": {"coordinates": [-84.196472, 30.433243], "type": "Point"}, "properties": {"attendance": 0, "attending": 0, "description": "descriptasd", "endTime": "2018-10-10 10:20:20", "eventID": 11, "eventName": "jonnjaunry", "firstName": "userFirst1", "lastName": "userLast1", "startTime": "2018-10-10 02:20:20", "userID": 1}, "type": "Feature"}], "type": "FeatureCollection"}

     162.243.15.139/getnearevents_alt?longitude=-84.294988&latitude=30.44161&userID=1 -- GET METHOD (latitude and longitude are the position of user)
         example output:
         [{'eventID': 47, 'description': 'Big95Sid, xd', 'attending': 0, 'startTime': '2016-11-16 00:30:10', 'attendance': 0, 'firstName': 'Arthur', 'lastName': 'KAPPA', 'userID': 29, 'longitude': 30.441011, 'eventName': 'Melee?', 'latitude': -84.299248, 'endTime': '2016-11-16 14:11:10'}, {'eventID': 44, 'description': 'Meeting with the Crew', 'attending': 0, 'startTime': '2016-11-16 00:00:58', 'attendance': 0, 'firstName': 'Koji', 'lastName': 'Harlow', 'userID': 15, 'longitude': 30.446051, 'eventName': "Don't be late or else you get fired", 'latitude': -84.299101, 'endTime': '2016-11-16 02:00:58'}, {'eventID': 43, 'description': 'help', 'attending': 0, 'startTime': '2016-11-16 23:00:21', 'attendance': 0, 'firstName': 'Koji', 'lastName': 'Harlow', 'userID': 15, 'longitude': 30.446051, 'eventName': 'plox', 'latitude': -84.299101, 'endTime': '2016-11-17 21:20:21'}, {'eventID': 49, 'description': 'more taco ', 'attending': 0, 'startTime': '2016-11-16 00:58:21', 'attendance': 0, 'firstName': 'Arthur', 'lastName': 'KAPPA', 'userID': 29, 'longitude': 30.446051, 'eventName': 'Taco Sequel', 'latitude': -84.299101, 'endTime': '2016-11-16 01:58:21'}, {'eventID': 48, 'description': 'Tacos', 'attending': 0, 'startTime': '2016-11-17 00:48:00', 'attendance': 0, 'firstName': 'Monica', 'lastName': 'Lamb', 'userID': 34, 'longitude': 30.446051, 'eventName': 'Free tacos', 'latitude': -84.299101, 'endTime': '2016-11-17 00:49:00'}, {'eventID': 10, 'description': 'descriptasd', 'attending': 0, 'startTime': '2018-10-10 02:20:20', 'attendance': 0, 'firstName': 'userFirst1', 'lastName': 'userLast1', 'userID': 1, 'longitude': 30.433243, 'eventName': 'jonnyspary', 'latitude': -84.281616, 'endTime': '2018-10-10 10:20:20'}, {'eventID': 11, 'description': 'descriptasd', 'attending': 0, 'startTime': '2018-10-10 02:20:20', 'attendance': 0, 'firstName': 'userFirst1', 'lastName': 'userLast1', 'userID': 1, 'longitude': 30.433243, 'eventName': 'jonnjaunry', 'latitude': -84.196472, 'endTime': '2018-10-10 10:20:20'}]     

     162.243.15.139/getevent_alt?&eventID=43 -- GET METHOD
        output: 
        {'eventID': 43, 'eventName': 'plox', 'description': 'help', 'startTime': '2016-11-16 23:00:21', 'latitude': 30.446051, 'endTime': '2016-11-17 21:20:21', 'userID': 15, 'longitude': -84.299101}

     162.243.15.139/adduser -- POST METHOD
        inputs: userName, firstName, lastName, password (Base64 encoded), email 
        output: -1 -- if Email exists in database
                -2 -- if UserName exists in database
                -3 -- if both Email and UserName already exist in database
                 1 -- if Success

     162.243.15.139/addevent -- POST METHOD
        inputs: event
        example input:
        {"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"userID" : 1, "description": "This is a test event","eventName": "Party_at_Juans_House","startTime": "2016-10-08 16:37:00","endTime": "2016-10-08 16:37:00"}, "type": "Feature"}
        output: "1"

     162.243.15.139/addevent_alt -- POST METHOD
        inputs: event
        example input:
        {"eventName": "jonnyspary", "startTime": "2018-10-10 02:20:20", "latitude": -84.281616, "endTime": "2018-10-10 10:20:20", "userID": 1, "longitude": 30.433243, "description": "descriptasd"}
        output: "1"
 
     162.243.15.139/editevent -- POST METHOD
        inputs: event
        example input:
        {"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"eventID": 10,"description": "This is a test event","eventName": "Party_at_Juans_House","startTime": "2016-10-08 16:37:00","endTime": "2016-10-08 16:37:00"}, "type": "Feature"}
        output: "1"

     162.243.15.139/editevent_alt -- POST METHOD
        inputs: event
        example input:
        {"eventID": 10, "eventName": "jonnyspary", "startTime": "2018-10-10 02:20:20", "latitude": -84.281616, "endTime": "2018-10-10 10:20:20", "longitude": 30.433243, "description": "descriptasd"}
        output: "1"

     162.243.15.139/login -- POST METHOD
        inputs: userName, password(Base64 encoded)
        output: user JSON object
        example output:
        {"userID":1,"userName":"John123","firstName":"John","lastName":"Mon"} -- if Success
        -1 -- if login failed

     162.243.15.139/attend -- POST METHOD (call when user is attending or canceling his attendance)
        inputs: userID, eventID
        output: "attending" -- if user is currently attending
                "not attending" -- if user is currently not attending

     162.243.15.139/getattendance?&eventID=1 -- GET METHOD
        inputs: eventID
        output: 
        [{"userID":1,"userName":"userName1","firstName":"userFirst1","lastName":"userLast1"},{"userID":2,"userName":"userName2","firstName":"firstname","lastName":"lastname"}, {"userID":3,"userName":"userName4","firstName":"Johny","lastName":"Jane"}, {"userID":4,"userName":"Jahn","firstName":"jolly","lastName":"jally"}, {"userID":15,"userName":"BigNice","firstName":"Koji","lastName":"Harlow"}, {"userID":16,"userName":"jonny1","firstName":"jon","lastName":"jonaa"}]   
***

