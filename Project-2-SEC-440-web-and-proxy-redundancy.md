In this project, I will first make all my vms have there each own Ip address and set up overall network.

for ha1 and ha2 will configure netplan
for web02 will configure nmtui 

Once this is complete, in order to ping google.com I will then add vyos rules

set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.1

HERE IS MY NETWORK STUFF web02, ha1, ha2.

WEB02 NMTUI:
![image](https://github.com/user-attachments/assets/10cfada7-2690-4957-a6b3-9348a24100ec)

ha1 netplan configuration:
![image](https://github.com/user-attachments/assets/e1479e7a-f3e9-4dcb-8102-194b6b923b9f)

ha2 netplan configuration:
![image](https://github.com/user-attachments/assets/ff3627e3-5378-4c4e-9800-7b11c8314e6c)


_________________________________________________________________________________________________

haproxy2 keepalived configuration:
![image](https://github.com/user-attachments/assets/d9d483d9-4b05-4a58-838b-ceb3c6e24472)

haproxy1 keepalived configuration:
![image](https://github.com/user-attachments/assets/3b30dde5-7988-436d-8082-5d865fc89a4c)

haproxy1.cfg:
![image](https://github.com/user-attachments/assets/3f711771-0da3-4562-9b8a-4e5ab8dc0512)

haproxy2.cfg:
![image](https://github.com/user-attachments/assets/10e758cd-9022-46af-9a62-b16518a17764)





RELFECTION:

For me there was really only 1 issue I had that took me a while and it was being able to use my virtual ip to curl web01 and web02. I later realised there was an error in my keepalived config file. After fixing it,  my curl became successful. Some peers in the google mail chat helped answer some of my questions. Other then that, very cool lab.



