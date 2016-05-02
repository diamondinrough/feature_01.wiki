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
### GitHub command line 
If you are using Linux environment, for example, CentOS, you may find it is handy to use Git command line. Some common commands
* Initialize your local repository  
git clone https://github.com/diamondinrough/feature_01.git  
* Setup the github account  
git remote set-url origin https://_your_github_accoun_@github.com/diamondinrough/feature_01.git  
* Setup your email address  
git config user.email _your email address_ 
* Create a branch based on the current branch  
git branch _branch-name_  
* Create a branch based on master  
git branch master (switch to master first)  
git branch _branch-name_ (create the new branch with specified name)  
* Check to see what branch you are at  
git branch
The one with "*" is the one in use  
* Switch to a different branch  
git checkout _branch-name_  
* Add new file or track new changes to the existing file  
git add myfile  
* Commit tracked changes to local repository  
git commit -m "my commit message"
* Push changes from local repository to remote repository  
git push
* If the branch is newly created locally    
git push -u origin mybranch  
* Rebase  
git rebase <source branch>  
for example, git rebase master, this will pull the changes from master into your current branch  
If there is conflict, you need to resolve it by opening the file and updating the session that is identified by ">>>>HEAD"
and check in the changes to your local branch   

### GitHub desktop    
If you are using Windows environment, you can use GitHub desktop, which has a graphical user interface    
https://desktop.github.com/    

Refer to [GitHub Tools](https://github.com/diamondinrough/feature_01/wiki/GitHub-Tools) for some useful information on the tools for GitHub   

# Coding Educational Materials 
[Coding Reference materials](https://github.com/diamondinrough/feature_01/wiki/Coding-Reference-Doc-for-DIR-Project)  