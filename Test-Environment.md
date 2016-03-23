# Database initialization  
Visit http://dev.mysql.com/doc/refman/5.7/en/mysql.html for help on how to use mysql's command shell  
If you don't have a database yet, you need to initialize it  
* Login to mysql shell  
mysql -u root -p  
* Run the init.sql to create database and tables  
source init.sql  
* Database name is DiamondRough  
* You can explore the table schema  
use DiamondRough;  
show tables;  
describe DIR_Teams;  ==> This shows the DIR_Teams table's definition  
select * from DIR_Teams; ==> This shows all the content in DIR Teams table  
If you want to learn more queries, visit http://dev.mysql.com/doc/refman/5.7/en/tutorial.html  
* Django migration  
The models.py in master branch is derived from the latest schema, so you just need to run the below command to inform Django about the change  
python manage.py migrate
If you run into error, follow the prompt, normally it asks you to run "python manage.py makemigrations" first.  

# Test data generation 
* Access mysql shell   
* For DIR_Teams  
LOAD DATA LOCAL INFILE "/opt/dir/tools/data/dir_teams.txt" INTO TABLE DiamondRough.DIR_Teams FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n' (team_name, team_description);

# Download latest source  
Either from Master branch or the branch that has your new code  
To match with production server, place it under /opt/dir, so it will be like this:  
/opt/dir/sitedir  

You may need to do Django migration again  
python manage.py migrate
If you run into error, follow the prompt, normally it asks you to run "python manage.py makemigrations" first.  
  
# Start up the server 
**Configuring a file to load options from outside of Django**  
In settings.py, change the DATABASE dictionary to look like this:

    database_cnf_path = '/opt/dir/etc/my.cnf'  
    DATABASES = {  
    'default': {  
            'ENGINE': 'django.db.backends.mysql',  
            'OPTIONS': {  
                'read_default_file': database_cnf_path  
            },  
        }  
    }  

Then create file my.cnf in /opt/dir/etc/
Type these lines in my.cnf:

[client]  
database = DiamondRough  
username = (your current user)  
password = (your mysql password)  
host = localhost  
port = 3306  


Then do:
  
cd /opt/dir  
source direnv/bin/activate  
cd sitedir  
python manage.py runserver 0.0.0.0:80  
**Wechat integration does not like port other than 80**  
Launch browser from CentOS Dekstop then type http://localhost:80/appuser  
If you want to access the application from outside of CentOS Desktop, the easiest way is to have CentOS configured with Bridge Adapter, then change CentOS firewall rule to enable HTTP, then you can access the GUI by typing the http://<VM's IP>:80/appuser  
 