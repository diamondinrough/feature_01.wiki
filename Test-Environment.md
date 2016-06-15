# Database initialization  
Visit http://dev.mysql.com/doc/refman/5.7/en/mysql.html for help on how to use mysql's command shell  
If you don't have a database yet, you need to initialize it  
* Login to mysql shell from tools/data  
mysql -u root -p  
* Run the init.sql to create database and tables  
source ../init.sql;  
* Database name is diamondrough  
* You can explore the table schema  
use diamondrough;  
show tables;  
describe dir_team;  ==> This shows the dir_team table's definition  
select * from dir_team; ==> This shows all the content in the dir_team table  
If you want to learn more queries, visit http://dev.mysql.com/doc/refman/5.7/en/tutorial.html  
* Django migration  
The models.py in master branch is derived from the latest schema, so you just need to run the below command to inform Django about the change  
python manage.py migrate
If you run into error, follow the prompt, normally it asks you to run "python manage.py makemigrations" first.  

# Test data  
* To load test data into diamondrough, access mysql shell from tools/data, and type  
use diamondrough;  
source load_data.sql;  
* To create a new set of data, use python to run datagen.py  
python datagen.py

# Download latest source  
Either from Master branch or the branch that has your new code  
To match with production server, place it under /opt/dir, so it will be like this:  
/opt/dir/sitedir  

You may need to do Django migration again  
python manage.py migrate
If you run into error, follow the prompt, normally it asks you to run "python manage.py makemigrations" first.  
  
# Start up the server 
**Configuring a file to load options from outside of Django**  

The DATABASES['default'] dictionary in settings.py should only have 'ENGINE' and 'OPTIONS'  

Create file my.cnf in /opt/dir/etc/  
Type these lines in my.cnf:
```
[client]  
database = DiamondRough  
user = (your current user)  
password = (your mysql password)  
host = localhost  
port = 3306  
```

Then do:
```
cd /opt/dir  
source direnv/bin/activate  
cd sitedir  
python manage.py runserver 0.0.0.0:80  
```
**Wechat integration does not like port other than 80**  
Launch browser from CentOS Dekstop then type http://localhost:80/appuser  
If you want to access the application from outside of CentOS Desktop, the easiest way is to have CentOS configured with Bridge Adapter, then change CentOS firewall rule to enable HTTP, then you can access the GUI by typing the http://<VM's IP>:80/appuser  

# Session Handling
* To set a session, go to the landing page and add /setpersonid/(session id number to be set). For example, if you were using a local host and wanted to set a person id of 12, the URL would be http://localhost/appuser/setpersonid/12.
* To verify a session has been set, check /getpersonid and the current session will be shown. In the relation to the example above, the URL would be http://localhost/appuser/getpersonid.
* Close the browser to reset the session.

# Setting up Apache and mod_wsgi (optional)  
Do:  
```
yum install httpd httpd-devel httpd-tools
```
Enter your virtual environment and do:  
```
pip install mod_wsgi
``` 
Create file wsgi.conf in /etc/httpd/conf.d/ and enter:  
```
LoadModule wsgi_module /root/dir/direnv/lib/python3.5/site-packages/mod_wsgi/server/mod_wsgi-py35.cpython-35m-x86_64-linux-gnu.so
```
(If apache can't find this file, navigate to the directory and replace with your .so file)  
  
Create file sitedir.conf in /etc/httpd/conf.d/ and enter:  
```
WSGISocketPrefix /var/run/wsgi
WSGIPythonPath PROJECT_PATH:VIRTUAL_ENV_PATH/lib/python3.5/site-packages

<VirtualHost *:80>
    WSGIDaemonProcess sitedir python-path=PROJECT_PATH:VIRTUAL_ENV_PATH/lib/python3.5/site-packages
    WSGIProcessGroup sitedir
    WSGIScriptAlias / PROJECT_PATH/sitedir/wsgi.py


    <Directory PROJECT_PATH/sitedir/>
        <Files wsgi.py>
            Order deny,allow
            Allow from all
        </Files>
    </Directory>

    Alias /static/ PROJECT_PATH/static/
    <Directory PROJECT_PATH/static/>
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```  
Replace PROJECT_PATH with the path to your django project and VIRTUAL_ENV_PATH with the path to your virtual environment.  
  
Open settings.py in the django project and add this at the bottom:  
```
STATIC_ROOT = os.path.join(BASE_DIR, STATIC_URL.strip('/'))
```
In your virtual environment, navigate to manage.py and run:  
```
python manage.py collectstatic
```
(when prompted, enter yes)  
  
Open the file /etc/sysconfig/selinux  
Change SELINUX to disabled  
  
Restart your VM  
  
Do:  
```
service mysqld start
service httpd start
```
  
Test to see if it works by going to localhost/appuser in a browser  
  
**If you get a 403 forbidden error:**  
The entire path to your django project and the project itself must have execute permissions for others class.  
For example, I had my project in /root/ which had permissions rwxr-x---, so I had to do:  
```
cd /
chmod o+x root
```
Then restart httpd