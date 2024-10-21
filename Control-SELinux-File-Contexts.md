Objectives:
Manage the SELinux policy rule that determine the default context for files and directories with the semanage fcontext command and apply the context defined by the SELinux policy to files and directories with the restorecon command.

WORKSTATION VM:

On your workstation, ssh into student@servera PASSWD = student > sudo -i (password student)
mkdir /custom
echo 'This is SERVERA.' > /custom/index.html
cat /etc/httpd/conf/httpd.conf  (In that config file, change documentroot to /custom and directory to /custom
sudo systemctl enable --now httpd
systemctl status httpd
semanage fcontext -a \
-t httpd_sys_content_t '/custom(/.*)?'
restorecon -Rv /custom
exit
exit
lab finish selinux-filecontexts


![image](https://github.com/user-attachments/assets/bf4604ee-1032-4c59-81f6-b073d2106d29)
