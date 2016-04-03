# Functional Flow
![Functional Flow](https://cloud.githubusercontent.com/assets/11450439/14235772/944be984-f9bc-11e5-954a-5062816f7101.png)   
## Chinese version
![Chinese Version of Functional Flow](https://cloud.githubusercontent.com/assets/11450439/13911155/fd92d5ca-eee9-11e5-89ed-403a376444a0.jpg)  
# Detail of Each Block  
## Wechat login
1. Access the Webapp from within Wechat  
1. Webapp will extract user's information  
1. If it is a new user with new openid, Webapp will create a record for this user with following information into dir_personnel table  
user name (Wechat nickname)  
Header image URL  
City    
Province/State  
Country  

## Home page/Landing page  
The Landing page displays three types of information
1. Rotating image with clickable links
1. Hot Teams
1. Most recent tasks
### Hot Team(group)
The Hot Team definition: the group with most interests, which is gauged by the total number of current members and the users that are waiting for approval to join the team  
The Landing page will display the hottest 4 groups  
### Most Recent Tasks
The most recent tasks are based on the task creation date/time  

## Team Detail
1. This page display the detail of the Team, including the number of new tasks for the team  
Definition of new task: Each task has three dates: creation, signup-due, completion. Any task that is still open for signup are new tasks.   
Once signup-due is reached, the task no longer accept signup request.    
1. End user can click on the "Join" button to request to join this team.
1. If user does not have enough personal info on record, he/she will be directed to a page to complete his/her personal information first, which includes the followings:  
Name (First Name, Last Name)  
Location (City,Province/State, Country)  
Occupation  
Resume (Talent or expectation from joining team or project)  
1. A form needs to be filled out with below info:  
Contact Info (Wechat or QQ ID)  
Self-introduction (Talent or Expectation from joining the team)  
Even if user has signup before, he/she will be asked everytime he/she signup a new team or task, since the situation may be different thus info will be different    
1. Administrator will review the request, then approve or reject the request  

## Task Detail  
This page display the detail for a tasks  
1. If the task is still open for signup (not pass the signup-due date yet), user can click on the "Join" button to request to join this task.  
1. If user does not have enough personal info on record, he/she will be directed to a page to complete his/her personal information first, which includes the followings:  
Name (First Name, Last Name)  
Location (City,Province/State, Country)  
Occupation  
Self-introduction (Talent or expectation from joining team or project)  
1. User will be asked to confirm joining the task, if user choose "yes" and the request is successfully processed by backend, a message will be displayed to user that he/she has joined the task successfully.      

# Open Questions
1. Having users to apply for any tasks without being part of any team. But that may pose some questions, such as "will those users be considered as part of the team when counting total team members for a task?".  What is the difference between a user being approved into a team and a user who just participate in any tasks. Does the approved users have anything to do with the "executive_team_member" status? Do we need the executive_team_member field?


