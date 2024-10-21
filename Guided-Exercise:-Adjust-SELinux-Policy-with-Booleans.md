ssh student@servera
sudo -i
passwd: student

edit /etc/httpd/conf.d/user.conf.

comment out 
![image](https://github.com/user-attachments/assets/73139211-92a4-408e-8179-a98694baac23)

enable httpd
systemctl enable --now httpd

open new terminal tab, ssh into student@servera
mkdir ~/public_html
echo 'This is student content on SERVERA.' > ~/public_html/index.html

Change the /home/student directory permissions to allow the Apache web service to access the public_html subdirectory.

chmod 711 ~

ls -ld ~

getsebool -a | grep home

setsebool -P httpd_enable_homedirs on

![image](https://github.com/user-attachments/assets/43970d8f-5983-419c-b91d-20d4a89af821)
![image](https://github.com/user-attachments/assets/ad695060-4f21-4545-8468-2fc5c7797d88)
