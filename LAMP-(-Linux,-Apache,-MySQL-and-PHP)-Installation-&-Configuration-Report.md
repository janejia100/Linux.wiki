# LAMP ( Linux, Apache, MySQL and PHP) Installation & Configuration Report


## System set to boot in multi-user.target (CLI)


Explanation: The above screenshot shows that my VM’s default target has been set to be  multi-user target by using the command: “sudo systemctl set-default multi-user.target”.
Static IP applied

Explanation: The above  screenshot shows the configuration for setting up Static IP. Edited the Netplan configuration file (/etc/netplan/99_config.yaml) to set a static IP (192.168.245.5/24), default gateway (192.168.245.1), DNS server (192.168.245.1) for interface “enp1s0” which is used for the LAMP web server. 


Explanation: The above 2 screenshots show this static IP address 192.168.245.5 or this VM  into /etc/hosts file in both VM and Host machine. 


Explanation: The above screenshot shows that the default NIc is unchecked for autostart. 



Explanation: The above screenshots show that VM’s NIC has been changed from “default” to “network1 :NAT ” which is the VM including Apache2 really uses. The VM can ping successfully to the internet, for example, www.gooogle.ca.
nftables installed and configured correctly

Explanation: The above screenshot shows that nftables service has been installed and enabled. It will start automatically on boot,  while ufw service is disabled and stopped so that ufw won’t start automatically on boot.
 



Explanation: The above screenshots show that: 
The given 5 firewall rules  have been configured(  allow Http with 80 port , ssh with 22 port , DNS udp with 53 port,  state of related, established packets in INPUT chain,  and “Default INPUT of  DROP” ) by root user account. 
With root account, using command “nft list ruleset > /etc/nftables.conf” persistently save the firewall rules into nftables configuration file, so that  system will auto load these rules from this configuration file on boot.
4. Apache configured and running

Explanation: The above screenshot shows that Apache2 has been installed and the service is enabled so that it automatically  starts ( running state )when the system boots up.  


Explanation: The above two screenshot shows that the VM’s NIC has been changed from “default” to “network1 :NAT ” which is what the VM including Apache2 really uses. Then, the VM can ping successfully to the internet, for example, www.gooogle.ca.


Explanation: The above two screenshot shows that HOST can access to VM apache’s main page via either http://192.168.245.5 or http://sjia7-ubuntu.











MariaDB configured and running

Explanation: The above screenshot shows that MariaDB service status is “Enabled” and active on boot, checking by the command “sudo systemctl status mariadb”.




Explanation: The above  screenshot shows that DATABASE “mylog” , my user account “User: sjia7,   Host : localhost” was created.My user account sjia7 has all privileges on the myblog database as well. 



Wordpress configured correctly

Explanation: The above  screenshot shows that :
.A virtual host file in /etc/apache2/sites-available/wordpress.conf  is created.
The new WordPress site has been enabled, which is telling Apache to enable a new virtual host configuration by creating a symbolic link from: /etc/apache2/sites-available/wordpress.conf ⮕ /etc/apache2/sites-enabled/wordpress.conf
Used systemctl to restart the apache service as  Apache does not automatically re-read its configuration files.


Wordpress showing in Firefox


Explanation: The above  screenshot shows that : I have successfully installed and registered  wordpress by using  the Database Name , Username and Password which  are configured  in mariadb, by using the following link from HOST’s Firefox: http://sjia7-ubuntu/blog/wp-admin/install.php
Blog accessed using local hostname resolution

Explanation: The above  screenshot shows that : I can successfully access to my blog  page by using local hostname resolution http://sjia7-ubuntu/blog/wp-admin/install.php



First blog post











Second blog post

10 submission with output of bash script of  a2-check


Explanation: The above  screenshot shows that : I have installed git and downloaded the  check bash by “git clone https://github.com/jmcarman/a2-check”, and set permission for execution. Run check bash. Got the output of file a2output.txt. It also shows the screenshots of the content of file “ a2output.txt”. 





