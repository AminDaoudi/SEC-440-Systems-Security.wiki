**Goal**
Protect and manage server security by using SELinux.

**Objectives**	
Explain how SELinux protects resources, change the current SELinux mode of a system, and set the default SELinux mode of a system.

Manage the SELinux policy rules that determine the default context for files and directories with the semanage fcontext command, and apply the context defined by the SELinux policy to files and directories with the restorecon command.

Activate and deactivate SELinux policy rules with the setsebool command, manage the persistent value of SELinux Booleans with the semanage boolean -l command, and consult man pages that end with _selinux to find useful information about SELinux Booleans.

Use SELinux log analysis tools and display useful information during SELinux troubleshooting with the sealert command.

**Sections**	
Change the SELinux Enforcement Mode (and Guided Exercise)

Control SELinux File Contexts (and Guided Exercise)

Adjust SELinux Policy with Booleans (and Guided Exercise)

Investigate and Resolve SELinux Issues (and Guided Exercise)

**Lab**	
Manage SELinux Security

Part 1: Guided Exercise: Change the SELinux Enforcement Mode

ssh student@servera

sudo -i 

Password = student

getenforce command is used to verify the current SELinux mode on servera machine.

Use the VIM /etc/selinux/config and edit the config file changing parameter to enforcing.

Once changed, grep SELINUX: grep '^SELINUX' /etc/selinux/config
Should show 
SELINUX=permissive
SELINUXTYPE=targeted

Verify SELinux mode by sshing into student@servera > getenforce

Return to student user and finish. 

![image](https://github.com/user-attachments/assets/4f691718-b283-4815-8541-014ae76bad54)



