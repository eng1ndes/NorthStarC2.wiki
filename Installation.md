Installing NorthStar C2 Web GUI is fairly easy.All you need is a web server capable of running PHP7 and MySQL along with it.The **install.sh** script has been tested and confirmed working on the following operating systems:

1. Ubuntu Server 14.04
2. Ubuntu Server 16.04
3. Ubuntu Server 20.04
4. Kali Linux 2019.4
5. Kali Linux 2020.2
6. Parrot OS Security 4.9.1

If you'd like to install NorthStar C2 on Microsoft Windows, please see [Windows Installation](https://github.com/EnginDemirbilek/NorthStarC2/wiki/Installation#windows-installation)

# Manual Installation
Should you encounter any problems during auto installation or your UNIX operating system is not currently supported for auto installation, manual installation is just like installing any other web application with a database.
<br>
<br>
Install the necessary packages
<br>
`apt-get install apache2 php libapache2-mod-php php-mysql mysql-server`
<br>
<br>
Clone the repo
<br>
`git clone https://github.com/EnginDemirbilek/NorthStarC2.git`
<br>
<br>
Create a database and import northstar.sql 
<br>
` cd /NorthStarC2 `
<br>
` sudo mysql -h localhost -u root -p `
<br>
` CREATE DATABASE databasename; `
<br>
` USE databasename; `
<br>
` SOURCE northstar.sql `
<br>
`INSERT INTO users(username,password) values('usernamehere',MD5('NorthyBoiPASSWORDHERENorthyBoi'));`
<br>
<br>
Edit the **conn.php** file
<br>
username = "root"
<br>
password = "passwordoftherootuser"
<br>
dbname = "databasename"
<br>
<br>
Copy the php files into the web server directory.
<br>
If you have any other web application running, please remove them from /var/www/html/ dir.
<br>
` cp -r /home/user/NorthStarC2/* /var/www/html/ `
<br>
<br>
Change owner of the web server directory
<br>
` chown -R www-data:www-data /var/www/html `
<br>
<br>
For security reasons, you can edit the /etc/mysql/my.cnf file accordingly:
<br>
Under the [mysql] line
<br>
bind-address = 127.0.0.1
<br>
skip-networking
<br>
<br>
Start the services
<br>
`systemctl start mysql `
<br>
`systemctl start apache2 `
<br>
<br>
You can also enable them if you want NorthStar C2 to start on boot
<br>
` systemctl enable mysql `
<br>
` systemctl enable apache2 `
<br>
<br>
If you've done everything right, you should be able to navigate to http://127.0.0.1/getin.php and login with the credentials you specified during the install 

# Windows Installation
We have tested and confirmed that NorthStar C2 server is operating as expected on
1. Windows Server 2019
2. Windows Server 2016
3. Windows Server 2012
4. Windows 10 1909
5. Windows 8


All you need is to have an [XAMP](https://www.apachefriends.org/tr/download) up and running and refer to manual installation steps for database queries.