### Functional Requirements
- An application must be able to login to the web server via a set of Techneaux-provided company credentials and maintain a persistent session with the web server until the application is uninstalled
- The API must store information about the user such as company name, employee name, phone number, and email address
- The API must be able to receive a picture of an issue, include a description, and post a ticket of the issue in an existing ticket database
- A user should be able to enter their location/site as a field for an issue 
- A company name could be associated with login credentials
- A user will not be able to logout without uninstalling the application

### Non-Functional Requirements
- Any request must be secured via SSL
- The API web server must be compatible with Ubuntu (Linux)
- There should be a limit on the image size (either resolution or memory size)
- The API could limit login requests on a set timeframe to prevent brute-force hacks
- The webserver could use nginix instead of apache