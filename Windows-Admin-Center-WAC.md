In this lab First thing I did was change network adapters from WAN to LAN for AD01, FS01 and WKS01. 

On AD01, I used sconfig to configure network settings, timezone, hostname and IP address.

hostname: ad01-amin
IP address: 10.0.5.5/24
domain joined: amin.local
![image](https://github.com/user-attachments/assets/e78ab59e-8ea2-4da9-860e-602ca8cb10c8)
![image](https://github.com/user-attachments/assets/e48b239f-04ec-4e94-a82d-322b5d8a9f88)


On FS01 I also used sconfig to configure network settings.

hostname: fs01-amin
IP address: 10.0.5.7/24
Domain joined: amin.local
![image](https://github.com/user-attachments/assets/c1ab4a88-a8a6-46a3-906b-593d15c7afda)
![image](https://github.com/user-attachments/assets/4797815f-b6e8-4c3b-ac9a-69a1e5dddc99)


for WKS01 I joined it to domain amin.local.
Set up networking by going to ethernet, ipv4 and changing IP address adding them mannually.

IP address 10.0.5.160
Net: 255.255.255.0
DNS: 10.0.5.1
GAteway: 10.0.5.5
![image](https://github.com/user-attachments/assets/d99a4b99-3abb-4928-abb7-b3e8fb8e36d2)

Got connection after that. 

Windows Admin center:

![image](https://github.com/user-attachments/assets/e4a2e8c4-7187-4fbf-80cd-c1fc3f8a7005)

Added 2 servers and 1 Windows PC. (ad01(server), fs01(server), wks01(Windows PC)

using the admin username and password, I am able to remote connect from  WAC to each box.

Since all are domain joined, I was able to use admin username and passwd to add domains in WAC.

![image](https://github.com/user-attachments/assets/653af05a-0918-4461-9b73-3d1854770dd1)
![image](https://github.com/user-attachments/assets/bbc80f06-d709-4f3d-8f28-732752856a32)
![image](https://github.com/user-attachments/assets/30937ef7-8e41-49dc-af29-ce6ffe341602)


Once they are in, I was able to remote connect to each box on WAC.

TROUBLESHOOTING ISSUES:

For a while, I was unable to access wks01-amin on WAC. The password kept failing. 

My solution for this was adding my admin user (amin-adm) to domain admins. Once I did that I tested the login again on WAC and it worked.
