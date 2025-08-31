OPS245 Assignment 2

Overview[​](http://heading/)
In Assignment 2 you will install configure a LAMP stack, which is an acronym that originally stood for Linux, Apache, MySQL and PHP. LAMP is a commonly used acronym and combination of technologies for hosting web based applications. In fact, newer technologies that have come along to replace elements of the LAMP stack tend to pick their name based on the letter in the acronym that they are providing services for (ie MariaDB or MongoDB, Perl or Python). You will then use this platform to install and host Wordpress (a popular free and open source content management system or CMS). You will also configure your firewall to further enhance the security of your computer system.
This assignment will be completed inside an Ubuntu VM similar to what you used in Assignment 1.
Do not use the old Ubuntu install, you will need to create a brand new one using the same install media that you used in Assignment 1. For this install, you can use a full GUI instead of the minimal installation. However, keep in mind that you will be changing the target to CLI for this VM.
If you need to redownload the image you can find it here:
https://ubuntu.com/download/desktop
The current version as of Winter 2025 is 24.04.2
The VM name and hostname for this Ubuntu VM will be “<username>-ubuntu”, replacing <username> with your actual username (ex. hheim-ubuntu)
Important information[​](http://heading/)
Weight: 15% of your overall grade
Due Date: April 10
Submission: You will be submitting your completed work through a series of screenshots on Blackboard. (See below.)





Setting your Ubuntu VM to command line[​](https://heading/)
Using the appropriate systemctl commands, set your Ubuntu vm to boot into CLI (multi-user.target) by default. Either reboot or use isolate to set it to CLI. Do the rest of the assignment using this interface.
Setting a static IP & hostname[​](http://heading/)
Set a static IP on your Ubuntu VM:[​](http://heading/)
use VIM or Nano to edit /etc/netplan/99_config.yaml (remember to use sudo)
substitute enp1s0 with the interface on your VM (confirm with ip a)
add the following configuration to the file:
network:
 	version: 2
 	renderer: networkd
 	ethernets:
    		enp1s0:
      			addresses:
        				- 192.168.245.5/24
     			 routes:
    			   	- to: default
          				   via: 192.168.245.1
    			  nameservers:
       	 			addresses: 192.168.245.1


Issue the following command to apply the changes. If you receive any error messages, check your configuration file (the yaml file is very finnicky so double and triple check for spacing and typos):
sudo netplan apply


Configuring local hostname resolution[​](https://heading/)
Edit /etc/hosts (on your Ubuntu VM and debhost) to allow local hostname resolution for username-ubuntu to 192.168.245.5
Test your network connectivity (both internally and to the internet) using ping before continuing.

Updating and Installing Packages[​](https://heading/)
Before proceeding make sure you have updated your system using apt.
Install the following packages using apt[​](http://heading/)
apache2: this is the Apache web server software.
php: this is the PHP server software, which allows Apache to run more complex websites.
php-mysql: this is a PHP extension that allows PHP to use a MySQL server.
mariadb-server: this is the database software.
wordpress: a popular LAMP application used to build websites.
nftables: a firewall designed as a replacement for iptables. It supports iptables syntax and translates them into nftables rules.
Configuring Your Firewall (nftables and iptables)[​](https://heading/)
Use systemctl to:
stop ufw and prevent it from starting automatically on boot
start nftables and configure it to start automatically on boot
Configure your firewall with the following rules (use iptables commlsands like we used in lab 7):
Add a rule to allow all incoming http traffic.
HINT: to figure out which port is required issue the command grep http /etc/services. You may need to pipe the output to head to see the top of the list. The required port is the first one listed.
Add a rule to allow all incoming ssh traffic.
HINT: to figure out which port is required issue the command grep ssh /etc/services. You may need to pipe the output to head to see the top of the list.
Set the default INPUT policy to drop.
Add the following rules to allow apt through the firewall, so you can install software and update the system.
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT
Save your firewall configuration
________________
How to save firewall config:
Step 1: Save your iptables rules
sudo iptables-save > /etc/iptables.rules
step 2: Create a systemd service
sudo nano /etc/systemd/system/iptables-restore.servicesu
[Unit]
Description=Restore iptables firewall rules
After=network-pre.target
Wants=network-pre.target

[Service]
Type=oneshot
ExecStart=/sbin/iptables-restore /etc/iptables.rules
ExecReload=/sbin/iptables-restore /etc/iptables.rules
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target

Step 3: Enable the service
sudo systemctl daemon-reload
sudo systemctl enable iptables-restore.service

Step 4: Test and reboot
sudo systemctl start iptables-restore.service
sudo iptables -L -n -v   # check rules are loaded
sudo reboot
sudo iptables -L -n -v   # confirm rules persist after reboot
________________

Configuring Apache[​](https://heading/)
Confirm the apache2 service is running using systemctl, and that it is set to start automatically on boot. Use the appropriate systemctl commands if either of these is not configured.
Confirm that you can connect to your web server using a web browser. Note: If you can't connect to it from outside the machine - perhaps your firewall is blocking access to the web server.
from your Ubuntu VM (you can test using lynx)
from the host (you can test using Firefox with your Ubuntu VM’s IP address). You should see the Apache Test Page.
I can not connect to internet, duo to using network1, not the default network adapter.
Configuring MariaDB[​](http://heading/)
Confirm the mariadb service is running using systemctl, and that it is set to start automatically on boot. Use the appropriate systemctl commands if either of these is not configured.
Run the mysql secure installation script by issuing the command sudo mysql_secure_installation and follow the prompts onscreen to:
Set the root password to your Seneca username
Remove anonymous users
Disallow root login remotely
Remove the test database and access to it
Reload the privilege tables
This following part is challenging so take your time and read the instructions to make sure you do it properly, we have to set up a dedicated user and database for wordpress:
You will need to run the following commands in a terminal on your Ubuntu VM.
Your adminusername is root
Your databasename is myblog
Your wordpressusername is your Seneca username sjia7
The password should also be your Seneca username sjia7
Your hostname is localhost
Connect to the database using the following command. Type the password when prompted:
mysql –h localhost –u root –p


Create the database:
CREATE DATABASE myblog;


Create the new user (change wordpressusername and password to your Seneca username):
CREATE USER sjia7@localhost IDENTIFIED BY 'sjia7';


Grant your new user privileges to that database (change wordpressusername and password to your Seneca username):
GRANT ALL PRIVILEGES ON myblog.* TO sjia7@localhost IDENTIFIED BY 'sjia7';


Reload the privilege tables:
FLUSH PRIVILEGES;










Configuring Wordpress[​](http://heading/)
Create a virtual host file in /etc/apache2/sites-available/wordpress.conf with the following contents:
Alias /blog /usr/share/wordpress
<Directory /usr/share/wordpress>
    Options FollowSymLinks
    AllowOverride Limit Options FileInfo
    DirectoryIndex index.php
    Order allow,deny
    Allow from all
</Directory>
<Directory /usr/share/wordpress/wp-content>
    Options FollowSymLinks
    Order allow,deny
    Allow from all
</Directory>


Enable the new WordPress site:
sudo a2ensite wordpress


Use systemctl to restart the apache service.
Edit the file /etc/wordpress/config-sjia7-ubuntu.php where username is your Seneca username. Add the following contents (changing username to your Seneca username where appropriate).
<?php
define('DB_NAME', 'myblog');
define('DB_USER', 'sjia7');
define('DB_PASSWORD', 'sjia7');
define('DB_HOST', 'localhost');
define('WP_CONTENT_DIR', '/usr/share/wordpress/wp-content');
?>


Open a web browser (ie Firefox) on your host and enter the following url: http://username-ubuntu/blog/wp-admin/install.php
http://sjia7-ubuntu/blog/wp-admin/install.php

Note: replace “username” with your actual username.
You should see a Wordpress Welcome/Setup page. Follow the prompts on screen and enter the appropriate information.
Use the Database Name, Username and Password you configured above in mariadb.
Set the title to Your Name's Blog. For example for me it would be "Hans Heim’s Blog"
Set the username to your Seneca ID.
Set the password to your Seneca ID. You may need to check the box to Confirm use of weak password
Set the email to your Seneca email address.
Click "Install Wordpress", you should see a "Success!" message.
