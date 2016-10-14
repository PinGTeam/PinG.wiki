Hello

So

You need to go to this IP

162.243.15.139

The following are the methods available:
***
     162.243.15.139/getallevents -- GET METHOD
     162.243.15.139/getnearevents?topLongitude=-176&topLatitude=8&bottomLongitude=170&bottomLatitude=-8
        example output:
        {"features": [{"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"description": "This is a test event", "eventName": "Party_at_Juans_House", "time": "2016-10-08 16:37:00", "userID": 1}, "type": "Feature"}], "type": "FeatureCollection"}
     162.243.15.139/adduser -- POST METHOD
        inputs: UserName, Name, LName
        output: userID
     162.243.15.139/addevent -- POST METHOD (available!!)
        inputs: location
        example input:
        {"geometry": {"coordinates": [-3.5123, 175.5], "type": "Point"}, "properties": {"description": "This is a test event", "eventName": "Party_at_Juans_House", "time": "2016-10-08 16:37:00", "userID": 1}, "type": "Feature"}
        output: "hello"
***

