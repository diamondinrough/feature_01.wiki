# 6/10/2016, Weekly Meeting
* Status update
* Group troubleshoot for profile page
* Settings button assigned to Bryan
* Milestone 8 created
* Warren assigned profile link footer

# 6/3/2016, Weekly Meeting
* Warren, Bryan, Chris, Yucheng status update
* Chris demo production server
* Warren given Complete personal information: GUI + Join Team Request: GUI
* Join Task Request and Team Detail Page Link moved out of Milestone 7

# 5/27/2016, Weekly Meeting
* Bryan and Warren status update  
* Display tasks, personal profile page and personal profile page back end  
* Fine tune profile settings, team detail page link to profile page assigned to Warren  
* Review database schema assigned to Michelle
* Research Apache integration with Django assigned to Chris  
* Review and approve join team request, complete personal information backend assigned to Bryan
* Complete personal information GUI assigned to Yucheng

# 5/20/2016, Weekly meeting
* Git training  
* Role assignment  
Bryan: Project Manager  
Chris: Architect  
Warren: Product Manager  
* Next week's task  
Chris to research issue on production server that external database configuration does not seemed to work  
Warren to complete profile setting GUI  
Yucheng to integrate profile GUI with Chris backend function  
Bryan to provide checkMemberStatus() function for Yucheng's Join Team GUI  

# 5/13/2016, Weekly meeting  
* Status update  
The integration of Profile GUI and backend was not successful. The backend did not provide any data for the GUI. Michelle will look into that during weekend  
Warren finished Profile Setting GUI, created pull request for the I18N, Profile setting GUI. But there were conflicts with master branch. Will need to merge with latest master and resolve conflicts  
Bryan completed Admin GUI for team and personnel table  
Chris completed Admin GUI for all tables  
* Next week's task  
Warren to fix conflict with master branch  
Michelle to fix the profile backend issue  
Yucheng to implement Join Team GUI  
Bryan to implement Join Team backend  
Chris to update profile backend function to provide education and employment info sorted by most recent first  

# 5/6/2016, Weekly meeting  
* Status update  
Yucheng is waiting for Michelle's backend to provide a missing couple fields  
Michelle need to test her changes over the weekend
Warren has completed the function for profile setting and demo the function. He will do some enhancement on look & feel and will checkin over the weekend  
The I18N implementation is not yet stable, we will shelf it for now and focus on finishing the functional pieces  
* Next week's tasks  
Warren to work on expand/retract button for tasks on Team Detail page  
Yucheng and Michelle to finish profile GUI if it is not completed over the weekend  
Yucheng to enhance All Task page using Java script to filter tasks by team  
Bryan to work on Team admin  
Christ to work on Task admin

# 4/29/2016, Weekly meeting  
* Status update
Bryan completed the code that save person_id to session with Wechat integration  
Yucheng completed the GUI code for profile, working on integration with Backend  
Yucheng will look into dynamic team filter on All Task page so that it does not require a round trip to Server  
Warren completed the GUI framework for profile setting, will integrate with backend in next milestone  
Warren did some experiment on how to expand and retract displayed tasks for Team Detail page, will fine-tune the implementation in next milestone  
Warren will check in I18N code to his own branch so that it is available to be tested in a different environment  
* Next milestone  
Finish up Profile and Profile Setting   
* Checkin process  
Developer will NOT check in code directly to master branch  
Developer will check in code to their own branch  
Developer will create pull request when code is ready  
Developer will request reviews from developers with most recent checkins of the affected source file, by adding comment to pull request and '@' the developers' GitHub IDs  
Reviewer will review code changes in pull request and approve them or suggest updates  
PM will merge pull request upon having approvals from all reviewers  

# 4/22/2016, Weekly meeting  
* Status update  
Bryan demoed how to use session to store information  
Warren demoed how to implement I18N/L10N using Django Framework  
Michelle showed her implementation of profile backend  
* Next week's tasks  
Bryan to update wechat function to save "person_id" to session    
Bryan to provide a setperson URL to save specific "person_id" to session    
Michelle and Yucheng to finish up profile page, so that Warren and Chris can integrate the profile setting page  
Warren to provide a down/up arrow on Team Detail page to expand/retract tasks list for the team  

# 4/15/2016, Weekly meeting
* Status update and demo of milestone #3  
Refactored some backend functions so that it is cleaner and better organized  
Completed functional flows as of now:   
Landing page --> All Team --> Team Detail --> Task Detail  
Landing page --> All Tasks --> Task Detail  
Landing page (Hot Teams) --> Team Detail --> Task Detail  
Landing page (Recent Tasks) --> Task Detail  
* Review tasks for milestone #4  
Session control  
I18N/L10N research and implementation demo  
Profile display  
Profile setting  
* GitHub training and process discussion  
System Advisor Mimi conducted a thorough GitHub training for the team  
We will come up with a version control process that developer will follow going forward  
We will collect feedback/suggestion on subjects for potential training that the DIR team may host during summer time  

# 4/1/2016, Weekly meeting
* Status update  
Bryan finished the backend support for Task detail  
Chris finished "Most Recent task" backend support and test data generation  
Michelle finished backend support for "All tasks" and some functions to support "Team Detail" page  
Warren finished the Landing page integration with "Most Recent task" backend, finished team detail page UI code and waiting for integration with backend   
YuCheng finished All Tasks UI and Task Detail UI. Currently working on integration with backend  
* Discussed and decided on a couple implementation standards   
Use CamelCase for function names  
Backend and GUI communication will be done using Python dictionary  
One GUI will call one backend function and that one backend function will provide all information the GUI needs in one JSON document (Python dictionary). The dictionary key will be derived from field name whenever applicable. Multiple values for a single key will be provided in the format of list. In the situation of no matching record found, backend will return an empty dictionary. Backend developer will provide a sample JSON document in GUI issue      
UI will be implemented following the moc design  
* Prepare for demo Saturday  
Warren will do the presentation:  
Landing page --> All Teams --> Team Detail  
Landing page --> Task detail  
Wiki info  
 
# 3/25/2016, Weekly meeting
* Bryan, Warren, Chris, Michelle and YuCheng updated their status
* Developers will check in their code for milestone #2 by Sunday to allow time for small bug fixes before demo  
* Warren will work with Chris on connecting Landing page's most recent task section with backend  
* Jeremy presented the functional flowchart, a translation of the Chinese flowchart and reflected conversations with Product Manager during the week  
* XiaoLing presented the schema which was updated according to latest product detail requirement    
 
# 3/18/2016, Weekly meeting  
* The 4 developers demoed milestone #1   
* Went thru the module communication flow in detail 
* Defined scope and assigned tasks for milestone #2, which will due in two weeks (4/1)  
Jessica to integrate Landing page with Controller   
YuCheng to implement All Tasks page  
Warren to implement Team Detail page and Task Detail page  
Michelle to implement backend support for All Tasks and Team Detail page  
Bryan to implement backend support for Task Detail page   
* Refined code checkin/delivery process 
When developer is ready to check in new changes, create a new branch based on Master branch  
In DIR chat group, give PMs and fellow developers a heads up on upcoming check in    
Merge your new changes into this new branch  
Test your changes with local CentOS VM  
Submit the changes to GitHub 
Create a Pull Request and inform PMs  
PMs will merge your branch into Master branch  
PMs will notify the group it is now ready for another delivery/check in  
* Recommended develoeprs to have unified testing environment  
* Discussed possibility of move meeting time ealier. The current time seemed to be the best choice for now. Will try to finish meeting within an hour.   
 
# 3/11/2016, Weekly meeting
* Bryan demoed Wechat integration written in Python    
* Jessica demoed landing page 
* Reviewed database schema. The 3/18 milestone will involves two tables: Personnel and Teams  
* Reviewed Django module communication flow  
* The 4 developers will coordinate delivery time frame offline. The goal is to have major code checked in by Sunday  
* Discussed GitHub usage: GitHub desktop, kdiff      

# 3/7/2016, Task assignment meeting
During 3/11 weekly meeting, Jessica will demo GUI practice project, Bryan will demo Python practice project. 
 
Went through all issues created so far. For each GUI issue, there will be a companion backend support issue.  

Discussed module communication flow.  

Assigned the following issues:
* Bryan will implement Wechat interface, it will save user information to database, then land on "Landing" Page  
* Jessica will implement "Landing" page, which has a clickable link for "All Teams" that leads to "All Teams" page  
* Warren will implement "All Teams" page, which will invoke "Controller" to retrieve teams information  
* Michelle will implement "Controller" to support "All Teams" data request, which retrieves teams information from MySQL database  

Scheduled to present above implementation during 3/18 meeting  

# 3/4/2016, Weekly meeting
**Status Update**  
Ali Cloud setup  
Schema Design  
Team member progress update on team assignments  

**To-Do**  
Ready assignments for members that are ready  
Jessica will be working on one of the assignments  
YuCheng will be working with Michelle for the landing page  
Bryan will be working on Wechat integration  


# 2/26/2016, Weekly meeting
Member self introduction   

**Status update**    
Django Installation  
Django Tutorials  

Brief Introduction on Agile  
2 Month Sprint Cycle  

# 2/19/2016, Project Kickoff
Talent survey  
Project overview  
Q&A  

Finished tasks:
* Requirement document (CrazyCheng/Michelle)   
Architecture update (Jason)
* Local Linux environment setup (Michelle)
* Local Windows environment setup (CrazyCheng)
* Translate document for practice project    
SAE provider in US (CrazyCheng)
* Project brainstorm (Michelle)  

Remaining tasks:
* HTML to Django interface (CrazyCheng)
* Front end backend interface definition (Michelle)
* Database Schema (Michelle) 
* Github training (Jason)


