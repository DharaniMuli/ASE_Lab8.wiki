# Introduction
User Authentication using JWT token
# Design/Implementation
We have followed below steps to successfully complete this lab assignment:
## Step -1: 
We make sure all the pre-requisites are ready before start of the project and below are the technologies/languages used:	
1.	WebStorm IDE
2.	Node
3.	Npm
4.	Expressjs : 
a.	Installation: npm install express
b.	Importing: const app= express();
5.	Angular
6.	JWT: 
* Installation: npm install jsonwebtoken
b.	Importing: const jwt= require(‘jsonwebtoken’);
7.	Cors: below are commands used
a.	Installation: npm install cors
b.	Importing: const cors = require(‘cors’);
c.	Enabling cors: app.use(cors());
8.	Also need to setup nodejs for porting
 


## Step-2: 
 As we are using Angular, we should create project using command “ ng new JWTAuthentication” and Using this command I have created components : 
ng g c login and mg g c home
## Step-3: 
 We have done the required configurations for components in the app.routing.module.ts file
## Step-4: 
 We have written below html code for home and login page as below
Login.html
 

Home.html
 
	
## Step-5: 
Our login.components.ts is  sending a request to nodejs server using url:http://localhost:8888/api/login for authentication and then it store received response  into local storage and navigate to home page along with response data received.



## Step-6:  We have our backend layer which handles authentication and creation of  JWT token.  By receiving request from “login” it creates token and send as  the same  with the response header and when it receives request from “getDetails” it verify the token received and authenticate and sends the payload as one of the response.

 

## Step-7: We are using local storage to get data from login component and sending a request along with “token” for verification using HttpHeaders and receiving payload as a response.
 
 

# Sample output
1.	Login page



2.	Home Page





# Issues/Limitations:
	None
# Team Contribution
## Dharani: 
* Implemented Login and Json Token generation.
* Contributed in the creation of Wiki page, report and lab submission.
## Chakra Pavan Kumar Kota: 
* Implemented Home page and JWT verification part.
* Contributed creation of Wiki page, report and lab submission.

# Conclusion:
 

