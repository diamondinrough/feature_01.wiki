# Development Environment  
**Setup an environment with below configuration**   
* CentOS 6.x  
* Django 1.9  
* Python 3.5  
* MySQL 5.7  

[CentOS Environment Setup](https://github.com/diamondinrough/feature_01/wiki/CentOS-VM-Setup)  
[Windows Environment Setup](https://github.com/diamondinrough/feature_01/wiki/Windows-Setup)  

**_Since our production environment is in CentOS 6, so it is recommended to have a CentOS VM for testing purpose._**  

Refer to [Testing Notes](https://github.com/diamondinrough/feature_01/wiki/Test-Environment) for some useful notes on how to setup and run your local test.  

# Delivery/Check-in process  
1. When developer is ready to check in new changes, create a new branch based on Master branch  
1. Merge your new changes into this new branch  
1. Test your changes with local CentOS VM  
1. Submit the changes to GitHub 
1. Create a Pull Request and inform reviews by adding a comment in Pull request (press "@" will show a list of developer's IDs)     
1. The reviewers will review the code and comment in Pull request with message of approval or suggestion of further update         
1. Once all reviewers approve the changes, PMs will merge your Pull request into Master branch  
1. PMs will notify the group it is now ready for another delivery/check in  

## GitHub Usage  
* Initialize your local repository  
git clone https://github.com/diamondinrough/feature_01.git  
* Create a branch from master  
git pull origin master  
git checkout -b <branch-name>  

Refer to [GitHub Tools](https://github.com/diamondinrough/feature_01/wiki/GitHub-Tools) for some useful information on the tools for GitHub   

# Coding Educational Materials 
[Coding Reference materials](https://github.com/diamondinrough/feature_01/wiki/Coding-Reference-Doc-for-DIR-Project)  