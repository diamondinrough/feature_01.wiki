# VM setup
1. Download a VM client if you don't have one  
For example, VirtualBox
Download Virtualbox from https://www.virtualbox.org/wiki/Downloads  

1. Download and Install a CentOS VM  
**Option 1(Recommended): CentOS Desktop**  
CentOS desktop provides a graphic user interface
Download CentOS iso image file http://lug.mtu.edu/centos/6.7/isos/x86_64/CentOS-6.7-x86_64-LiveDVD.iso  
Follow instruction to create a Virtual Machine for CentOS   https://wiki.centos.org/HowTos/Virtualization/VirtualBox/CentOSguest  
Configure the VM  
Type: Linux  
Choose: "Rehat 64-bit" or "Other 64-bit"  
You can leave other configurations as default, except Hard Disk size, default 8GB is not enough. You should configure to have 20GB or more.  
Start up the VM
Choose "Install to Hardisk" then follow instruction  
Shutdown the VM  
Access Settings>Storage, then remove iso DVD configuration  
Start up the VM  
**Option 2: CentOS server**  
This version provides shell, no graphical user interface  
Download CentOS iso image file http://lug.mtu.edu/centos/6.7/isos/x86_64/CentOS-6.7-x86_64-minimal.iso   
Configure the VM similar to CentOS Desktop  
Start up VM  
Follow instructions to install VM  
After reboot, login to shell  
Check network settings using "ifconfig". If you only see "lo", you will have to change network configuration, set ONBOOT to "yes", Example below:  
[root@localhost ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth0    
DEVICE=eth0  
HWADDR=08:00:27:E2:5C:A8  
TYPE=Ethernet  
UUID=c5e917b3-6caa-4167-b85f-0d7a06532f66  
ONBOOT=yes  
NM_CONTROLLED=yes  
BOOTPROTO=dhcp  
Then bring up the interface by issuing command "ifup eth0"  
1. Start up CentOS VM  
Access Console  
With CentOS desktop, you can use "Terminal" from within desktop.  
You can also access console using SSH client, for example, putty. Here are the steps:  
**Make sure if sshd service is running**  
service sshd status  
**If not running, start it up**  
service sshd start  
**Find out the IP of your CentOS VM**  
ifconfig eth0   
**Then connect to this IP using your SSH client**  
Note that the default network configuration for the VM is "NAT", you may not be able to connect directly to port 22 of The VM's IP. You can shutdown the VM, then access Settings>Network, change Adapter to "Bridged Adapter", start up the VM again, its IP should be accessible from SSH client  
If you are DHCP to assign the IP address for your CentOS VM, when IP is changed, this would cause connection failure from your client, you would then need to find out the new IP and connect again. So it is not ideal if the IP keeps changing, unless you can configuration a static IP or your DHCP configuration will keep the same IP assignment for the session  

# Django/Python setup
1. change into root  
su -  
then provide your root password  
Although this is not a recommended in general, since it is your own VM, should be OK  

1. Enable EPEL repo  
yum install epel-release  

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
**Option 2 (Recommended): If you want to change default installation location**  
Specify --prefix if you want to install all python files to a specific directory:   
CXX=g++ ./configure --enable-shared --quiet --prefix /opt/python    
make  
make altinstall  
ln -s //opt/python/bin/python3.5 /usr/bin/python3.5  
echo "/opt/python/lib/python3.5" > /etc/ld.so.conf.d/python35.conf  
echo "/opt/python/lib" >> /etc/ld.so.conf.d/python35.conf  
ldconfig

1. **(Optional)** download apache  
yum install httpd mod_ssl httpd-devel  

1. **(Optional)** compile mod_wsgi if necessary  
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
With the python version you like, for example python3.5  
mkdir /opt/dir  
cd /opt/dir  
_**using "/opt" to match with our production server, your can create the virtual environment somewhere else for your practice project**_   
virtualenv direnv --python=python3.5  

1. activate the virtualenv  
source direnv/bin/activate  

1. install django  
pip install django  

1. check django version  
django-admin --version  

1. deactivate the virtualenv  
deactivate  

1. Follow Django tutorials if you haven't done that  
For example  
**To create the project**  
django-admin startproject projectname  
**To bootstrap the database**   
python manage.py migrate  
**To create the admin user**  
python manage.py createsuperuser  
**start the server**  
_MAKE SURE THAT THE FIREWALL RULE DOES NOT BLOCK ACCESS TO port 8000, otherwise it will NOT be accessible outside of the VM_   
python manage.py runserver 0.0.0.0:8000    
**start the app**  
python manage.py startapp polls  
**follow tutorial for more practices on how to use Django**    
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

1. To make mysql server startup automatically on your next boot of the VM  
chkconfig mysqld on

1. find temporary root password for mysql  
grep 'temporary password' /var/log/mysqld.log  

1. use mysql client to change root password  
mysql -uroot -p  
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';  

1. use mysql client to create the database for your app  
create database <database name>;  

1. start virtualdev  
pip install mysqlclient         

1. change Django project setting for your practice Django project   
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
This is only necessary if you did not install mysql-server in the VM but would like to install mysqlclient, so that yor app can connect to a remote MySQL server     
yum install mysql-devel  
pip install mysqlclient  