Welcome to the EE461L-Project wiki!

# Here is Our Project Plan:

## Summary:
Our team's plan is to work on the front end and back end components of the web application in synchronicity by splitting into two teams based on experience and interest. The approach we are taking to organizing our functions is an MVC model. The front end team will largely handle the "View" portion of this model and the user perspective of the "Controller" which will connect to the back end. The back end team will handle the "Model" portion of the functionality with the two points to connection being receiving and interpreting inputs from the "Controller" and sending updates in the "Model" to the "View" in front end. These basic points of connection will be our first priority to more easily enable testing as we add new features. From there, we will address the differences in "View" based on whether a user in logged in and establish the different accessible pages that display Database management and Project management.

## Division of Work:
* The Front End will be handled by Sohaib and Rachel. This team will be using React.js and HTML.
* The Back End will be handled by Yue and Mona.
* Lian will rotate between Front End and Back End as the workload requires

## Our Tools of Choice:
* **For our front end** we will be using HTML for our coding language because of past experience. Our front end team has some experience with HTML already and because the language is largely considered easy to learn by the coding community, this should allow the focus to be on executing the programming concepts we learn in class rather than on the minutiae of the specific language. Furthermore we like the built in style elements that HTML has that will help us make the web application look professionally done. To further enhance this aspect of our project, we will also be using React.js and JSX for access to better libraries. Additionally, its use of a Virtual DOM should allow page refreshes from user interactions to occur faster than just using HTML.
* **For our backend** coding and encryption we will be using Python as the coding language and Flask as our framework. We chose this route because based on our research, Flask's process of connecting to a database seemed the most straight forward, requiring only a package and a database URL.
* **For our database** we will be using MongoDB because of the flexibility in its structure, allowing us to expand and adjust our document based database as we continue with our project. We also liked that MongoDB was open-source as opposed to Google Cloud Datastore. Furthermore, the search queries for MongoDB are supposed to be much faster than other options because of its use of RAM.
* **For our cloud hosting** we will be using Heroku. Based on price, it proved to be the cheapest option for our project given that it won't get a lot of traffic. It also seemed to better facilitate a more agile approach than other options like Google and have an overall lower barrier to entry for beginner. This in particular was important to our team because none of us have previous experience on this topic.


