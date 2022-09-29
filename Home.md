Welcome to the Capstone-2 wiki!

This project aims to create a web application which would allow users, based on location, to find the nearest / open public washroom in Ottawa. I would be using React and Node, along with some APIs / datasets from the city of Ottawa, to create this project. The project should be a balanced front end / back end web application: the bulk of the data will be from the APIs, but users will also be able to add their entries to flag locations that have publicly accessible washrooms. The target audience for this applications will be Ottawans, and will likely be accessing this application via their mobile devices.

The database schema will be composed of 3 tables: users, washroom information and votes. The users table contains your generic users information, while the washroom information table will contain the information submitted by different users about washrooms (location, hours open, type of washroom, cleanliness). The votes table will keep track of the upvotes/downvotes submitted by different users about the washrooms. 

Basic user flow would be as follows:
1) Finding a washroom:
    - Enter your location, either by using grid coordinates or a cross street;
    - The application will provide you some recommendations rank ordered by closest;
  
2) Submitting a washroom:
    - what type is it (porta potty, gas station etc)?
    - hours available;
    - location.

The landing page will likely be an interactive map that will show points on the map that have public washrooms and the user will be able to use some filtering options on it. An optional page will be in place to have the user input a location and then populate a list (with map hyperlink) to the nearest washroom. 


