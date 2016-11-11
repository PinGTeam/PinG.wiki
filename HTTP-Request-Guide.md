Hello

So

You need to go to this IP

162.243.15.139

The following are the methods available:
***
     162.243.15.139/getallevents -- GET METHOD [DEPRICATED]
     
     162.243.15.139/getnearevents?longitude=-176&latitude=-8 -- GET METHOD (latitude and longitude are the position of user)
        example output for both methods:
        {"features": [{"geometry": {"coordinates": [-84.281616, 30.433243], "type": "Point"}, "properties": {"description": "descriptasd", "endTime": "2018-10-10 10:20:20", "eventID": 10, "eventName": "jonnyspary", "firstName": "userFirst1", "lastName": "userLast1", "startTime": "2018-10-10 02:20:20", "userID": 1}, "type": "Feature"}, {"geometry": {"coordinates": [-84.196472, 30.433243], "type": "Point"}, "properties": {"description": "descriptasd", "endTime": "2018-10-10 10:20:20", "eventID": 11, "eventName": "jonnjaunry", "firstName": "userFirst1", "lastName": "userLast1", "startTime": "2018-10-10 02:20:20", "userID": 1}, "type": "Feature"}, {"geometry": {"coordinates": [-84.295052, 30.443047], "type": "Point"}, "properties": {"description": "Babby Shower", "endTime": "2016-11-04 02:59:46", "eventID": 16, "eventName": "Adrian Appreciation Party", "firstName": "Koji", "lastName": "Harlow", "startTime": "2016-11-03 23:59:46", "userID": 15}, "type": "Feature"}], "type": "FeatureCollection"}
     
     162.243.15.139/getnearevents_alt?longitude=-176&latitude=-8 -- GET METHOD (latitude and longitude are the position of user)
     example output for this method: 
     ['{"eventID": 10, "eventName": "jonnyspary", "startTime": "2018-10-10 02:20:20", "firstName": "userFirst1", "latitude": -84.281616, "lastName": "userLast1", "endTime": "2018-10-10 10:20:20", "userID": 1, "longitude": 30.433243, "description": "descriptasd"}', '{"eventID": 11, "eventName": "jonnjaunry", "startTime": "2018-10-10 02:20:20", "firstName": "userFirst1", "latitude": -84.196472, "lastName": "userLast1", "endTime": "2018-10-10 10:20:20", "userID": 1, "longitude": 30.433243, "description": "descriptasd"}']

     162.243.15.139/adduser -- POST METHOD
        inputs: userName, firstName, lastName, password (Base64 encoded), email 
        output: -1 -- if Email exists in database
                -2 -- if UserName exists in database
                -3 -- if both Email and UserName already exist in database
                 1 -- if Success
 
     162.243.15.139/editevent -- POST METHOD
        inputs: event
        example input:
        {"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"eventID": 10,"description": "This is a test event","eventName": "Party_at_Juans_House","startTime": "2016-10-08 16:37:00","endTime": "2016-10-08 16:37:00"}, "type": "Feature"}
        output: "1"

     162.243.15.139/editevent_alt -- POST METHOD
        inputs: event
        example input:
        {"eventID": 10, "eventName": "jonnyspary", "startTime": "2018-10-10 02:20:20", "latitude": -84.281616, "endTime": "2018-10-10 10:20:20", "userID": 1, "longitude": 30.433243, "description": "descriptasd"}
        output: "1"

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
        
***

