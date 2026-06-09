Read Me

The application will contain 2 separate executable files. One for the C# frontend, one for the Java backend. The frontend executable file will be contained inside of a folder called AutomationOfJ_Frontend, which is required for .NET MAUI apps. The name of this executable file will be AutomationOfJ. The JAR file is called AutomationOfJ_Backend.

The names of certain folders will be off. The backend in its entirety is stored inside a folder called "demo." This is because we were initially experimenting with Springboot, and it auto generated a project called "Demo." We ended up using this project solution for the entire backend, and changing the name of the folder would cause some reference issues. This same issue arose with our frontend, which is stored inside of a folder called "LoginPage." While experimenting with .NET MAUI, we had a project just for the login and register pages, but then we ended up using it for the entire frontend. We were able to change the name of the .csproj file successfully to AutomationOfJ after figuring out some name changing issues, but changing the name of the LoginPage folder would cause even more issues. 

The location of all C# code and XAML files for the frontend is immediately shown upon entering the "Software Engineering Project/LoginPage" folder.
All Java source code is located within "Software Engineering Project/demo/src/main/java/Software/Engineering/demo.

The system requires that the user has MySQL installed on their computer running as a service. Our code has hard-coded information about the MySQL database needed. That is, the database needs to be run on localhost:3306 with a username of "root" and a password of "AutomationOfJsProject277319@". If you wish you use your pre-existing username and password, you would have to navigate through the source code and go through "demo/src/main/resources/application.properties". You must change the 3 lines defining the datasource.url, datasource.username, and datasource.password then recompile the entire project into a new executable file. With the way the API is coded, however, you do still have to user localhost:3306 as part of the url.

Inside the Sprint 2 zip folder, there will be 2 SQL queries. One of which will create the database (schema) as well as its tables while the other populates the "inventory", "menuitem", and "table" tables since they are static in nature. These can be run in MySQL workbench. The tables will be all initially populated with an attached employeeId of the 1 predefined manager and have a base status of "Clean". Inventory items will be given a base stock of 10.

Because of the nature of the backend, you will have to use the run the program to register the users yourself during testing. The backend encrypts passwords before storing them, so pre inputting them is difficult. For the 5 employees, you can input the names and contact information however you would like, but the username as passwords must be as follows:

Manager: 
	Username: manager1
	Password: 1234567!
Waiter 1:
	Username: waiter1
	Password: 1234567!

Waiter 2:
	Username: waiter2
	Password: 1234567!

Waiter 3:
	Username: waiter3
	Password: 1234567!

Waiter 4:
	Username: waiter4
	Password: 1234567!

If registering users does not work or the system crashes, it is more than likely that there is issues with the backend connecting to the database.