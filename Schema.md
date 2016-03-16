# DIR Schema
![Database Schema](https://cloud.githubusercontent.com/assets/11450439/13802161/2fd780b4-eaf6-11e5-8fb1-d00d60a9976a.png)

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
