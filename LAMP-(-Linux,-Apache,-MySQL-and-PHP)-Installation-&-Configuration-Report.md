# LAMP ( Linux, Apache, MySQL and PHP) Installation & Configuration Report


## System set to boot in multi-user.target (CLI)
<img width="1028" height="389" alt="A1-1 1" src="https://github.com/user-attachments/assets/46a80eed-5499-416a-a4f7-7590867b4984" />
<img width="967" height="573" alt="A2-1 2-CLI" src="https://github.com/user-attachments/assets/34f17888-b255-4f97-9048-a1cb146a9dc4" />


Explanation: The above screenshot shows that my VM’s default target has been set to be  multi-user target by using the command: “sudo systemctl set-default multi-user.target”.
## Static IP applied
<img width="1124" height="975" alt="A2-2 1-netplan" src="https://github.com/user-attachments/assets/59cf3f6e-0706-4b63-9ee4-7c4ead32e401" />

Explanation: The above  screenshot shows the configuration for setting up Static IP. Edited the Netplan configuration file (/etc/netplan/99_config.yaml) to set a static IP (192.168.245.5/24), default gateway (192.168.245.1), DNS server (192.168.245.1) for interface “enp1s0” which is used for the LAMP web server. 
<img width="766" height="373" alt="A2-2 2-VM-Hostfile" src="https://github.com/user-attachments/assets/5c0d0153-8f39-4d68-a5b4-074e21c732ec" />
<img width="922" height="475" alt="A2-2 3-ip-debhost-hostsfile" src="https://github.com/user-attachments/assets/944ae0e3-6223-4b55-a43b-faa7438dc78e" />

Explanation: The above 2 screenshots show this static IP address 192.168.245.5 or this VM  into /etc/hosts file in both VM and Host machine. 

<img width="1006" height="467" alt="A2-2 4-set-new-ip-nic" src="https://github.com/user-attachments/assets/44ddbb59-5c36-422b-81c4-cfa3f4e57b16" />

Explanation: The above screenshot shows that the default NIc is unchecked for autostart. 


<img width="995" height="597" alt="A2-2 5-ping-success" src="https://github.com/user-attachments/assets/5566e6cb-f0cb-4d96-b72b-3e95626345a2" />

Explanation: The above screenshots show that VM’s NIC has been changed from “default” to “network1 :NAT ” which is the VM including Apache2 really uses. The VM can ping successfully to the internet, for example, www.gooogle.ca.
## nftables installed and configured correctly
<img width="999" height="954" alt="A2-3 1-nftable-start" src="https://github.com/user-attachments/assets/6ec4be8f-71b6-484d-9f16-61a8f9d2c2c9" />

Explanation: The above screenshot shows that nftables service has been installed and enabled. It will start automatically on boot,  while ufw service is disabled and stopped so that ufw won’t start automatically on boot.
 

<img width="975" height="756" alt="A2-3 2-nftable-config" src="https://github.com/user-attachments/assets/b50cc404-2318-4980-8320-0db86bd84046" />


Explanation: The above screenshots show that: 
The given 5 firewall rules  have been configured(  allow Http with 80 port , ssh with 22 port , DNS udp with 53 port,  state of related, established packets in INPUT chain,  and “Default INPUT of  DROP” ) by root user account. 
With root account, using command “nft list ruleset > /etc/nftables.conf” persistently save the firewall rules into nftables configuration file, so that  system will auto load these rules from this configuration file on boot.

## 4. Apache configured and running
<img width="1248" height="614" alt="A2-4 1-apahe-run" src="https://github.com/user-attachments/assets/1c10937a-c3da-4ba3-9964-cbc5748bb080" />


Explanation: The above screenshot shows that Apache2 has been installed and the service is enabled so that it automatically  starts ( running state )when the system boots up.  
<img width="1387" height="1070" alt="A2-4 2-apache-from-IP" src="https://github.com/user-attachments/assets/f9844f0a-28ca-43d5-90a8-077fc21cef61" />


Explanation: The above two screenshot shows that the VM’s NIC has been changed from “default” to “network1 :NAT ” which is what the VM including Apache2 really uses. Then, the VM can ping successfully to the internet, for example, www.gooogle.ca.

<img width="1232" height="523" alt="A2-4 2-apache-main-hostname" src="https://github.com/user-attachments/assets/32e170ec-e0fe-448d-89f4-c050ae035dda" />

<img width="1387" height="1070" alt="A2-4 2-apache-from-IP" src="https://github.com/user-attachments/assets/8080360f-03a6-4ecc-a58c-fd9e8ad4d113" />

Explanation: The above two screenshot shows that HOST can access to VM apache’s main page via either http://192.168.245.5 or http://sjia7-ubuntu.


## MariaDB configured and running
<img width="890" height="764" alt="A2-5 1-maria-running" src="https://github.com/user-attachments/assets/d5577547-115c-47c9-95ea-dcac24531389" />


Explanation: The above screenshot shows that MariaDB service status is “Enabled” and active on boot, checking by the command “sudo systemctl status mariadb”.

<img width="902" height="957" alt="A2-5 2-mariadb-install" src="https://github.com/user-attachments/assets/f615af05-7198-4002-929f-f293d060973e" />

<img width="1033" height="990" alt="A2-5 3-mariaDB-config" src="https://github.com/user-attachments/assets/a79f730c-fab3-4524-adb9-a475eccc3782" />
<img width="855" height="1080" alt="A2-5 3-mariadb-install2" src="https://github.com/user-attachments/assets/516aedc9-3dd6-44d1-b9e8-6fa173c564a9" />
<img width="1042" height="729" alt="A2-5 4-mariadb-createdb" src="https://github.com/user-attachments/assets/17a1376b-33be-43dd-97af-f0396b54c1f8" />
<img width="1079" height="964" alt="A2-5 5-mariadb-show-result" src="https://github.com/user-attachments/assets/0f6e8dd8-33d6-4b73-913d-c5b927999a83" />


Explanation: The above  screenshot shows that DATABASE “mylog” , my user account “User: sjia7,   Host : localhost” was created.My user account sjia7 has all privileges on the myblog database as well. 



Wordpress configured correctly

Explanation: The above  screenshot shows that :
.A virtual host file in /etc/apache2/sites-available/wordpress.conf  is created.
The new WordPress site has been enabled, which is telling Apache to enable a new virtual host configuration by creating a symbolic link from: /etc/apache2/sites-available/wordpress.conf ⮕ /etc/apache2/sites-enabled/wordpress.conf
Used systemctl to restart the apache service as  Apache does not automatically re-read its configuration files.


## Wordpress showing in Firefox
<img width="922" height="608" alt="A2-6 1-wordpress-enalbed-restart-apache" src="https://github.com/user-attachments/assets/221c1164-e554-4f1c-83ec-4f258cf0adb8" />


Explanation: The above  screenshot shows that : I have successfully installed and registered  wordpress by using  the Database Name , Username and Password which  are configured  in mariadb, by using the following link from HOST’s Firefox: http://sjia7-ubuntu/blog/wp-admin/install.php
Blog accessed using local hostname resolution

<img width="1045" height="658" alt="A2-8 1-2blogs" src="https://github.com/user-attachments/assets/ac157959-710f-45cc-9148-b2b39e69655b" />

Explanation: The above  screenshot shows that : I can successfully access to my blog  page by using local hostname resolution http://sjia7-ubuntu/blog/wp-admin/install.php



First blog post
<img width="932" height="985" alt="A2-8 2-BLOG1" src="https://github.com/user-attachments/assets/859d78c0-d1b5-4d83-b198-0fc1f5b8040f" />

