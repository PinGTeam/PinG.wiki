IOS Development:

Due to an error from my computer while uploading our info to the git repository, we lost all of our source code and had to restart today.

So that being said, we created all the basic UI for the login screen and the map, along with said buttons for both screens.
Outside of just xcode UI development, we created a few functions in the Swift code despite our total lack of knowledge of Swift:
refresh(), which refreshes the map to show all the new events. Once we understand how to call for events from the middle-tier, we can finish it later
centerView(), called whenever the refresh button is pressed as well as when the app is first started, simply center the map to the user
LocationManager(), lets the API know when new mapping information is available, and calls the CenterView function when it first runs to center the map on the apps startup.

We finished essentially all of the basic UI elements, we will certainly be done with event and login functionality once the team shows us how we can call for that information from the database as well as give that information to the database. 