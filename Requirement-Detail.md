# Functional Flow
![Functional Flow](https://cloud.githubusercontent.com/assets/11450439/13911171/1fffb9ac-eeea-11e5-8206-febf081a5d87.png)   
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



