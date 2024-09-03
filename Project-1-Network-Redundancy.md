**Network Configurations:**

WEB 01 Configurarion:

![image](https://github.com/user-attachments/assets/dae0de4c-c84c-4d4f-b4e1-194e81bc9aa1)

VYOS1 Configuration:

![image](https://github.com/user-attachments/assets/3712199e-d46e-4ab7-ae5d-21dd36c39642)

VYOS NETWORK COMMANDS:
Set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN  (FOR BOTH MACHINE)
set interfaces ethernet eth2 description OPT   

set interfaces ethernet eth0 address 10.0.17.12/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth2 address 10.0.6.2/24


VYOS2 Configuration:

![image](https://github.com/user-attachments/assets/8ac14caf-5414-49c5-b201-e11d06ba71a0)

VYOS Configurations:
set interfaces ethernet eth0 address 10.0.17.72/24
set interfaces ethernet eth1 address 10.0.5.3/24
set interfaces ethernet eth2 address 10.0.6.3/24

XUBUNTU-WAN

![image](https://github.com/user-attachments/assets/e607aeab-88d7-4a44-8d85-2108ba32d83f)


XUBUNTU-LAN

![image](https://github.com/user-attachments/assets/749aae26-a196-4cb3-9136-218b6846333a)


