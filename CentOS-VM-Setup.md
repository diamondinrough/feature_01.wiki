# VM setup
1. Download a VM client if you don't have one  
For example, VirtualBox
Download Virtualbox from https://www.virtualbox.org/wiki/Downloads  

1. Download and Install a CentOS VM  
Download CentOS iso image file http://lug.mtu.edu/centos/6.7/isos/x86_64/CentOS-6.7-x86_64-LiveDVD.iso  
Follow instruction to create a Virtual Machine for CentOS   https://wiki.centos.org/HowTos/Virtualization/VirtualBox/CentOSguest  
Choose "Install to Hardisk" then follow instruction  
Shutdown the VM  
Access Settings>Storage, then remove iso DVD configuration  
Start up the VM  

1. Start up CentOS VM  
Access Console

# Django/Python setup
1. Enable EPEL repo  
sudo yum install epel-release  

1. Ready development environment  
yum groupinstall development  
yum install zlib2-devel openssl-devel sqlite-devel bzip2-devel python-devel openssl-devel openssl-perl libjpeg-turbo libjpeg-turbo-devel zlib-devel giflib ncurses-devel gdbm-devel xz-devel tkinter readline-devel tk tk-devel kernel-headers glibc libpng gcc-c++  

1. Get the python version you would like to install that supports Django version  
For example, 3.5.1, which is compatible with Django 1.9 at the moment    
wget 'https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz'  
tar -xzf 'Python-3.5.1.tgz'  
cd ./Python-3.5.1  
**Option 1: If you want to use default alternate installation location**  
CXX=g++ ./configure --enable-shared --quiet    
make  
make altinstall  
ln -s /usr/local/bin/python3.5 /usr/bin/python3.5  
echo "/usr/local/lib/python3.5" > /etc/ld.so.conf.d/python35.conf  
echo "/usr/local/lib" >> /etc/ld.so.conf.d/python35.conf  
ldconfig  
**Option 2: If you want to change default installation location**  
Specify --prefix if you want to install all python files to a specific directory:   
CXX=g++ ./configure --enable-shared --quiet --prefix /opt/python    
make  
make altinstall  
ln -s //opt/python/bin/python3.5 /usr/bin/python3.5  
echo "/opt/python/lib/python3.5" > /etc/ld.so.conf.d/python35.conf  
echo "/opt/python/lib" >> /etc/ld.so.conf.d/python35.conf  
ldconfig

1. (Optional) download apache  
yum install httpd mod_ssl httpd-devel  

1. (Optional) compile mod_wsgi if necessary  
wget "https://github.com/GrahamDumpleton/mod_wsgi/archive/4.2.8.tar.gz"  
tar -xzf '4.2.8.tar.gz'  
cd ./mod_wsgi-4.2.8  
./configure --with-python=/usr/local/bin/python3.3  
make  
make install 
ldconfig 

1. install virtualenv  
yum install python-pip  
pip install virtualenv  
**If you run into the below problem when trying to install virtualenv
Retrying (Retry(total=4, connect=None, read=None, redirect=None)) after connection broken by 'ProtocolError('Connection aborted.', gaierror(-2, 'Name or service not known'))': /simple/virtualenv/  
Please try adding a new name server to /etc/resolv.conf, for example Google's  
nameserver 8.8.8.8  

1. create virtualenv  
* With the python version you like, for example python2.7  
mkdir ~/newproject  
cd ~/newproject  
virtualenv newenv --python=python2.7  

1. activate the virtualenv  
source newenv/bin/activate  

1. install django  
pip install django  

1. check django version  
django-admin --version  

1. deactivate the virtualenv  
deactivate  

1. start a new project  
django-admin startproject projectname  

1. to bootstrap the database  
python manage.py migrate  

1. to create the admin user  
python manage.py createsuperuser  

1. start the server  
**MAKE SURE THAT THE FIREWALL RULE DOES NOT BLOCK ACCESS TO port 8000,  **
otherwise it will NOT be accessible outside of the VM  
python manage.py runserver 0.0.0.0:8000  

1. start the app  
python manage.py startapp polls  

1. follow tutorial for more practices on how to use Django    
https://docs.djangoproject.com/en/1.8/intro/tutorial01/  

# MySQL setup
* Follow instructions in http://dev.mysql.com/doc/refman/5.7/en/linux-installation-yum-repo.html  

1. install repo  
yum localinstall  mysql57-community-release-el6-7.noarch.rpm  

1. install mysql community server  
yum install mysql-community-server  

1. install mysql-devel so that you can download and compile mysql-python in virtualdev environment   
yum install mysql-devel  

1. start mysql server with default config  
service mysqld start  

1. find temporary root password for mysql  
grep 'temporary password' /var/log/mysqld.log  

1. use mysql client to change root password  
mysql -uroot -p  
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!'; 

1. use mysql client to create the database for your app  
create database <database name>;  

1. start virtualdev  
pip install MySQL-python   
** mysql-python does not support Python 3. For python 3 do: pip install mysqlclient   

1. change Django project setting  
DATABASES = {  
    'default': {  
        'ENGINE': 'django.db.backends.mysql',   
        'NAME': 'DB_NAME',  
        'USER': 'DB_USER',  
        'PASSWORD': 'DB_PASSWORD',  
        'HOST': 'localhost',   # Or an IP Address that your DB is hosted on  
        'PORT': '3306',  
    }  
}  

1. migrate again with new setting  
python manage.py migrate  

1. create the supseruser so that it is available in MySQL database  
python manage.py createsuperuser  

1. start up the server  
python manage.py runserver 0.0.0.0:8000  

# install additional packages  
## install pycurl  
yum install libcurl-devel  
pip install pycurl  

## install mysqlclient  
This is an alternative solution if you are using python3, with which the mysql-python is incompatible  
If you did not install mysql server, run the followings  
yum install mysql-devel  
pip install mysqlclient  