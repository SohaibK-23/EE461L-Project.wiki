Welcome to the EE461L-Project wiki!

# Here is Our Project Plan:

## Summary:
Our team's plan is to work on the front end and back end components of the web application in synchronicity by splitting into two teams based on experience and interest. The approach we are taking to organizing our functions is an MVC model. The front end team will largely handle the "View" portion of this model and the user perspective of the "Controller" which will connect to the back end. The back end team will handle the "Model" portion of the functionality with the two points to connection being receiving and interpreting inputs from the "Controller" and sending updates in the "Model" to the "View" in front end. These basic points of connection will be our first priority to more easily enable testing as we add new features. From there, we will address the differences in "View" based on whether a user in logged in and establish the different accessible pages that display Database management and Project management.
***

> Conventions: Our current naming conventions for coding will be lowercase words and each word will be separated by an underscore. These naming conventions will be used for both functions and variables. Other conventions will be added here as the need arises and discussion in Slack and bi-weekly meetings.

## Division of Work:

* The Front End will be handled by Sohaib and Rachel. This team will be using React.js and HTML/CSS.
* The Back End will be handled by Yue and Mona.
* Lian will rotate between Front End and Back End as the workload requires

### Daily Scrums and Bi-Weekly Checkpoints
Our intention as we progress through the project is to post daily progress and intended progress in our Slack channel, pulling up on calls to address issues as they arrive. We also meet via Zoom Wednesdays at 8pm and Saturdays at 10am to discuss our progress, any issues, and our general plan for the following week. A log of our discussion is kept in a shared document and tangible progress over the past 3-4 days will be uploaded to Github. During these meetings, work will be further divided to each person based on our timeline and needs.

## Web Application Architecture:
![Web Application Architecture Sketch](https://github.com/sohaibi/EE461L-Project/blob/main/461L%20Web%20Application%20Architecture.png?raw=true)
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/506e362f-7697-4f7c-9e2b-d12d3c1a06ba/Overall_Flowchart.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210214T163441Z&X-Amz-Expires=86400&X-Amz-Signature=acdcb2aa2b60e098c080d32ac75db4138b7cbf0d2c8707a2d6b58d336aa2b08c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Overall_Flowchart.png%22)
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/506e362f-7697-4f7c-9e2b-d12d3c1a06ba/Overall_Flowchart.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210228T042132Z&X-Amz-Expires=86400&X-Amz-Signature=8da99ad4400e33b4ecc2c037949fa8f3447bdc9555031639ee248c09ba74c843&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Overall_Flowchart.png%22)

## Our Tools of Choice:
* **For our front end** we will be using HTML for our coding language because of past experience. Our front end team has some experience with HTML already and because the language is largely considered easy to learn by the coding community, this should allow the focus to be on executing the programming concepts we learn in class rather than on the minutiae of the specific language. Furthermore we like the built in style elements that HTML has that will help us make the web application look professionally done. To further enhance this aspect of our project, we will also be using React.js and JSX for access to better libraries. Additionally, its use of a Virtual DOM should allow page refreshes from user interactions to occur faster than just using HTML.
* **For our backend** coding and encryption we will be using Python as the coding language and Flask as our framework. We chose this route because based on our research, Flask's process of connecting to a database seemed the most straight forward, requiring only a package and a database URL.
* **For our database** we will be using MongoDB because of the flexibility in its structure, allowing us to expand and adjust our document based database as we continue with our project. We also liked that MongoDB was open-source as opposed to Google Cloud Datastore. Furthermore, the search queries for MongoDB are supposed to be much faster than other options because of its use of RAM.
* **For our cloud hosting** we will be using Heroku. Based on price, it proved to be the cheapest option for our project given that it won't get a lot of traffic. It also seemed to better facilitate a more agile approach than other options like Google and have an overall lower barrier to entry for beginner. This in particular was important to our team because none of us have previous experience on this topic.

## Features Summary
_Feature summaries are also used to mark user story issues._
### SR1: PoC shall be delivered within budget and schedule constraint, with periodic updates to stakeholders.
* Github for pushing code.
* Slack for communication and daily meetings
* Project managements will be implemented through document-sharing services and wiki for documentation. 
* Constantly confirm that each feature maps to a SR and SN.

### SR2: PoC App shall have a front-web application that allows users to enter inputs and views outputs.
* User Sign-In Page.
* Create a new project page and log into existing projects page.
* Hardware Checkout page
* Dataset Page
* Clear Layout of the webpage.

### SR3: PoC App shall have a mechanism for encrypting user-id and password. 
* Use the algorithm and the interface in Python Cryptography module to encrypt user-id and password.
* Pop-up ID to indicate the status of an incorrect password, and the option to reset my password, and the strength of a password.
* Enable two-factor authentication 

### SR4: PoC App shall have a mechanism for creating new projects or accessing existing projects.
* Page with all current user projects
* Database to keep projects
* Function where you download a data set and specifies what project to use it for.

### SR5: PoC App shall have a database for maintaining user login credentials, project codes, project details, resource details.
* Search in database and dataset
* (advanced) preview the dataset
* Download dataset as a zip
* Host at least 10 from Physionet
* Database for user information


### SR6: PoC App shall be hosted on cloud for easy accessibility
* Cheap and easy to maintain.
* Monitor, control, and report the usage.It creates a snapshot of the data stored so that the data may not get lost even if one of the servers gets damaged. 

### SR7: PoC App shall work reliably at all times
* Test cases for User Security, Database creation, and Hardware Sets
* Properly download zip
* Able to login (userid match password)
* Available to correctly search the history
* Able to access, edit, and delete the projects/ information.
* Fast and reliable web loading time

### SR8: PoC shall provide capabilities for efficient progression to a deployed app
* Set up a framework that we can add and test features through (be constantly shipping).

### SR9:Have mechanism for requesting data from published data sources 
* Using physionet to request data from published data sources.
* (advanced, prof suggestion) Preview the first few data in each list
* Web users are able to download the data in zip files.
* (advanced) Being able to request image and music from dataset

### SR10: PoC App shall a mechanism for retrieving information from the database 
* There should be automatic update of user info and hardware availability. 
* retrieve information when the user requests to “check out” hardware to update the change in availability.
* page to look at things available for update.
* user login database

