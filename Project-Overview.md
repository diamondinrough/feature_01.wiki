# Overview
Rough is a companion software service for Professor Lu’s entrepreneurship course. We want to design a system to scale this course to a worldwide audience. Through this service, staff and students will be able to manage coursework, progress, and achievement. But more importantly, we will provide tools to help students manage and showcase the actual projects they undertake.

The crown jewel of Rough is Diamond, a platform that allows potential employers to “bid” for students. This platform will allow companies to present offers to students, and allow students to compare jobs and ultimately choose the ones they are satisfied with. Rough helps students gain visibility in their industry; Diamond helps them negotiate the best offer they can get.

## Architecture
Architectural Graph  
### User Management   
![User Management](https://cloud.githubusercontent.com/assets/11450439/13134812/52c53c3e-d5bf-11e5-9a80-dc435541eefc.png)
 
### Bidding System  
![Bidding System](https://cloud.githubusercontent.com/assets/11450439/13134815/581b1db6-d5bf-11e5-9c63-b3b0009236a4.png)
 

# Stage 1
## Features

### Product mockup in Chinese  
https://modao.cc/app/b2ed44011995778652c4f5684a8587c127069494

**The mockup provides the following information**
* Visual Design
* Navigation
* Fields

### A simple flowchart in English  
![English Flowchart](https://cloud.githubusercontent.com/assets/11450439/13134817/5c1ac2b8-d5bf-11e5-8977-0c4d0f233b47.png)



### User Management  
* New User fills out registration form  
* Task manager review new user's request and grand permission into the project  
* User management: remove, add and modify  
* Task manager management: remove add and modify  
  
### Tasks Management  
* Create new task  
* Modify existing task  
* Delete existing task  

## Technologies

### GUI
* HTML
* CSS
* JavaScript
* AJAX
* Jquery
* Bootstrap  

### Backend
* Django/Python
* MySQL

### Schema
Information to be considered  
**User**  
Name  
Gender  
City  
Team (one person can belong to multiple teams)  
Position  
Goal/Dream  
Occupation  
School (one person can attend to multiple schools)  
Major (one person can have more than one major)    
Time in school  
Company  
Job title  
Time with the job  
User creation time  
Flag of whether he/she is in the execution team member  

**Task**  
Task name    
Task leader    
Task description  
Task members  
Task team category   
Task creation time  

# Stage 2
Project bidding system
Detail TBD

# Stage 3
CRM management
Detail TBD