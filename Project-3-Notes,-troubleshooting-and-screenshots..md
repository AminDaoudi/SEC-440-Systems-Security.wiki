Configure network u1,u2,u3:


u1 Netplan

![image](https://github.com/user-attachments/assets/7708b94d-fc93-4a68-9a78-53d5624b8c2b)


u2 Netplan

![image](https://github.com/user-attachments/assets/84e6c63a-d0c5-495e-8732-c16829ae656e)


u3 Netplan

![image](https://github.com/user-attachments/assets/34c99492-642b-4efc-a175-2cdbb07bcd42)


ping 201,202,203 - Successful.


Next:
ALL 3 BOXES:
sudo apt update

sudo apt install mariadb-server

Once installed go to config file for mariadb

sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf

u1:
![image](https://github.com/user-attachments/assets/a84d3bc7-ee16-483b-8085-911258980878)

u2:
![image](https://github.com/user-attachments/assets/e8cc5212-de6a-4b44-b519-08381d0dfe18)

u3:
![image](https://github.com/user-attachments/assets/fc675637-cdda-4a52-840e-f4054c9876cf)



after setting that up I did systemctl status mariadb and it shows as active.

When doing the NC command on u2 and u3, it shows successful connection. This is when the status is still active. When I stop MariaDB it fails. On all machines.

When the machine failed to start, my nc command connection refused.


TROUBLESHOOTING:

Reverted all 3 machines and restarted from scratch from what molly was explain in the group chat. - Same outcome

I saw fatimas solution and it was to go to /etc/mysql/mariadb.conf.d/50-server.cnf and change 127.0.0.1 to 0.0.0.0 - Same outcome

I tried changing a configuration on /var/lib/mysql/grastate.dat.

safe_to_bootstrap: 0  (changed to 1) - Didn't work.

Next I tried this:

sudo ufw status - INACTIVE
sudo ufw enable - ACTIVE
sudo ufw allow ssh
sudo ufw allow 3306
sudo ufw allow 4567
sudo ufw allow 4568
sudo ufw allow 4444

restarted on both u1 and u3 machines, MariaDB shows active except u2 still unactive.

SOLUTION: There were some configurations on u2 MariaDB config file that were misspelled. I corrected them restarted MariaDB and it worked. All 3 boxes MariaDB is now active. 

ss -tlpn command for u1:

![image](https://github.com/user-attachments/assets/05e05a4e-6d89-496b-9d43-60cce1f1604e)

nc -zv 10.0.5.201 3306 command for u2 and u3:
![image](https://github.com/user-attachments/assets/d31a649a-4216-4272-9763-091f40c5aa28)

![image](https://github.com/user-attachments/assets/9ed13478-49c8-4ac4-9c29-15e4804ba7bd)

Next I went on haproxy and edited /etc/haproxy/haproxy.cfg
![image](https://github.com/user-attachments/assets/aed70b37-9a88-4fe4-a770-ea1b3ad9811c)

After this, I went on web01 and web02 and installed php-mysql and restarted apache. Went on xubuntu LAN and tested my index.php file and it worked.
![image](https://github.com/user-attachments/assets/245128ae-e57e-40c3-8679-889c2377304f)

On mariadb DATABASES AND TABLES;

To create a database you:

![image](https://github.com/user-attachments/assets/bfc2c138-45e5-4e58-ae1c-b35e6837bd51)

Once it is created run the command "USE PETS;"

once you're in the PETS database you want to create a tables called cats;

![image](https://github.com/user-attachments/assets/03c331e8-56a9-4c0d-bbc4-5e98cf016db0)

once you created that table, you can run the command SHOW TABLES; and under Tables_In_Pets it should show the table you created called Cats.

![image](https://github.com/user-attachments/assets/e035800c-a0d0-4cf3-ac77-d48071da5838)

Once this is created head over to web01 and web02 and make sure httpd is still active

Create a .php and .html file in your /var/www/html directory.

![image](https://github.com/user-attachments/assets/531eaff4-f992-44c8-b240-171847c56ab6)

html file:
![image](https://github.com/user-attachments/assets/35de3f2c-2bbc-4a39-bfa4-c6f84915d109)

Go to your /etc/hosts on your WAN and add in this:
![image](https://github.com/user-attachments/assets/8b40d2f4-98bc-4be4-9a70-cd514d2edea5)

This is pulling the Ip address and when you type in web-cluster.amin.local, its using the virtual Ip address to go into your httpd.

![image](https://github.com/user-attachments/assets/8f470ec0-da70-4ded-865a-dc014dc77bdd)

Shutting down ha1 web01 and u1 and test redundancy.




