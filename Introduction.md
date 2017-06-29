The whole project consists broadly of three apps. These apps are as follows
* Forum
* Website
* Moderator

### * Forum
Forum app is the actual directory of the project where the execution starts. It contains **settings.py** file for the project containing the settings to run project. Its also consists of urls.py file which include urls for itself and for every other app. Every operation related to user like user login, register, confirmation emails etc are handled by this app.

### * Website
Website app is main part of project with which the user interact. This app is responsible for providing user with interface for asking questions, answering questions, reading questions and voting on them.

### * Moderator
Moderator app is responsible for administrative works. Users with administrative privileges interact with this app. Its provides a structured way of dealing with database. It provide an interface for deletion of questions. Updating the previleges of users, updating or adding categories. It also provide the statistics regrading the number of users, number of answered and unanswered questions. 