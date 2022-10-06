Welcome to the Capstone-2 wiki!

This project aims to create a web application which would allow users, based on location, to find the nearest / open public washroom in Ottawa. I would be using React and Node, along with some APIs / datasets from the city of Ottawa, to create this project. A mapping API will also be used for the landing page of the web app. The project should be a balanced front end / back end web application: the bulk of the data will be from the APIs, but users will also be able to add their entries to flag locations that have publicly accessible washrooms. The target audience for this applications will be Ottawans, and will likely be accessing this application via their mobile devices. As a shift worker, I know how difficult it can be to find washrooms when you're out and about (especially during COVID). For some reason Ottawa has a lot of random porta potties riddled in random spots, so having user generated information on where to find these will be useful for those of us who work all around the city at odd hours.

The database schema will be composed of 3 tables: users, washroom information and votes. The users table contains your generic users information, while the washroom information table will contain the information submitted by different users about washrooms (location, hours open, type of washroom, cleanliness). The votes table will keep track of the upvotes/downvotes submitted by different users about the washrooms. To add a location, a user will have to sign up.

Basic user flow would be as follows:
1) Finding a washroom:
    - Enter your location, either by using grid coordinates or a cross street;
    - The application will provide you some recommendations rank ordered by closest;
  
2) Submitting a washroom:
    - what type is it (porta potty, gas station etc)?
    - hours available;
    - location.

A copy of the Database can be found here: Capstone2-DB-diagram.pdf](https://github.com/StephaneXavier/Capstone-2/files/9726382/Capstone2-DB-diagram.pdf)



