# Database initialization
If you don't have a database yet, you need to initialize it  
* Login to mysql shell  
mysql -u root -p  
* Run the init.sql to create database and tables  
source init.sql  
* Database name is DiamondRough  
* Django migration  
The models.py in master branch is derived from the latest schema, so you just need to run the below command to inform Django about the change  
python manage.py migrate

# Test data generation  
* For DIR_Teams  
LOAD DATA LOCAL INFILE "/opt/dir/tools/data/dir_teams.txt" INTO TABLE DiamondRough.DIR_Teams FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n' (team_name, team_description);

# Start up the server 
cd /opt/dir  
source direnv/bin/activate  
cd sitedir  
python manage.py runserver 0.0.0.0:80  
**Wechat integration does not like port other than 80**  
 
