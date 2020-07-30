Our project is centered around the home page. From there, you can access the rest of our app. Our app has four views (Food Update/List and Workout Update/List) that are using the Database Handler component to connect to the database. We used external APIs to retrieve weather information and get calorie counts. We used voice recognition to get the user's food information. We used Java threads for our API calls.

The Activity Tracker displays a weekly view of the user's activities. The user can edit this information which gets sent to a database, SQLite. Our database data gets stored for when the user wants to view their recent activities.

The Food Tracker also displays a weekly view. The user can input what they have eaten and it is stored in our database.

The Calorie Calculator uses an external API to calculate the user's calories. The calorie calculator retrieves the diet information from our SQLite database. The API is the Edamam Recipe Search API, which we use to calculate the calories. We call the API for each item in the user's food tracker, and retrieve the calories.

The Weather Page uses an external API to display the weather in the user's current city. The user inputs their location and the Open Weather Map API retrieves the weather information.