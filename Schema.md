# DIR Schema
![Database Schema](https://cloud.githubusercontent.com/assets/11450439/13519393/5959926a-e18c-11e5-8c7a-1f381b7fc573.png)

# Relationships between Tables   

## One to Many  
DIR_Personnel  DIR_Education_History  
DIR_Personnel  DIR_Employment_History  
DIR_Personnel  DIR_Task_Assignments  
DIR_Personnel DIR_Team_Assignments  
DIR_Personnel  DIR_Person_Position_Assignments  
DIR_Positions  DIR_Team_Positions  

## Lookup Tables  
DIR_Tasks  
DIR_Teams  
DIR_Position  
