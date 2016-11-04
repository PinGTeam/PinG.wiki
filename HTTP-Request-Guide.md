Hello

So

You need to go to this IP

162.243.15.139

The following are the methods available:
***
     162.243.15.139/getallevents -- GET METHOD [DEPRICATED]
     
     162.243.15.139/getnearevents?longitude=-176&latitude=-8 -- GET METHOD (latitude and longitude are the position of user)
        example output for both methods:
        {"features": [{"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"eventID" : 1, "description": "This is a test event", "firstName":"jonny", "lastName": "jonnayy"," "eventName": "Party_at_Juans_House", "startTime": "2016-10-08 16:37:00","endTime": "2016-10-08 16:37:00", "userID": 1}, "type": "Feature"}], "type": "FeatureCollection"}
     
     162.243.15.139/adduser -- POST METHOD
        inputs: userName, firstName, lastName, password (Base64 encoded), email 
        output: -1 -- if Email exists in database
                -2 -- if UserName exists in database
                -3 -- if both Email and UserName already exist in database
                 1 -- if Success

     162.243.15.139/addevent -- POST METHOD
        inputs: event
        example input:
        {"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"userID" : 1, "description": "This is a test event","eventName": "Party_at_Juans_House","startTime": "2016-10-08 16:37:00","endTime": "2016-10-08 16:37:00", "userID": 1}, "type": "Feature"}
        output: "1"

     162.243.15.139/login -- POST METHOD
        inputs: userName, password(Base64 encoded)
        output: user JSON object
        example output:
        {"userID":1,"userName":"John123","firstName":"John","lastName":"Mon"} -- if Success
        -1 -- if login failed

        
***

