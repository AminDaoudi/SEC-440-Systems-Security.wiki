**Network Configurations:**

WEB 01 Configurarion:

![image](https://github.com/user-attachments/assets/dae0de4c-c84c-4d4f-b4e1-194e81bc9aa1)

VYOS1 Configuration:

![image](https://github.com/user-attachments/assets/3712199e-d46e-4ab7-ae5d-21dd36c39642)

VYOS1 NETWORK COMMANDS:
Set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN  (FOR BOTH MACHINE)
set interfaces ethernet eth2 description OPT   

set interfaces ethernet eth0 address 10.0.17.12/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth2 address 10.0.6.2/24

NAT SOURCE RULES (both vyos machines)
set nat source rule 10 description "Nat from lan to wan"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade

set nat source rule 20 description "nat from opt to wan"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade

Nat destination rules(Both Machines)

set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port 80
set nat destination rule 10 inbount-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80

rule 20:

set nat destination rule 20 description SSH->WEEB01
set nat destination rule 20 destination port 22
set nat destination rule 20 inbount-interface eth0
set nat destination rule 20 translation address 10.0.5.100
set nat destination rule 20 translation port 22
COMMIT
SAVE



VYOS2 Configuration:

![image](https://github.com/user-attachments/assets/8ac14caf-5414-49c5-b201-e11d06ba71a0)

VYOS Configurations:
set interfaces ethernet eth0 address 10.0.17.72/24
set interfaces ethernet eth1 address 10.0.5.3/24
set interfaces ethernet eth2 address 10.0.6.3/24

FOR BOTH VYOS SYSTEMS.
set high-availability vrrp group WAN vrid 152
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN address 10.0.17.102/24

set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN address 10.0.5.1/24

set high-availability vrrp group OPT vrid 30
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT address 10.0.6.1/24

For vyos01
set high-availability vrrp group (REPLACE GROUP NAME, LAN WAN OPT) priority 200
For vyos02
set high-availability vrrp group (REPLACE GROUP NAME, LAN WAN OPT) priority 100

XUBUNTU-WAN

![image](https://github.com/user-attachments/assets/e607aeab-88d7-4a44-8d85-2108ba32d83f)

For tests: Install net tools - sudo apt install net-tools

XUBUNTU-LAN

![image](https://github.com/user-attachments/assets/749aae26-a196-4cb3-9136-218b6846333a)


Reflections, Problems and solutions:

My first issue going into this project was getting successful pings on web01, xubunut wan and lan.
My solution for these issues was re-do-ing the network configurations. I belive at first, I had added the wrong addresses and gateways. Once solved, 
there was successful pings.

My second issue that I one of my vrrp's was failing. Solution was to power off VYOS 1 and check if VYOS 2 has backup. Then power on VYOS 1 and check if comes back as master.

This lab was a great first lab to refresh my brain from all the commands. It is a great refresher lab.
