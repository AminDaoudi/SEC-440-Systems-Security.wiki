In this lab First thing I did was change network adapters from WAN to LAN for AD01, FS01 and WKS01. 

On AD01, I used sconfig to configure network settings, timezone, hostname and IP address.

hostname: ad01-amin
IP address: 10.0.5.5/24
domain joined: amin.local

On FS01 I also used sconfig to configure network settings.

hostname: fs01-amin
IP address: 10.0.5.7/24
Domain joined: amin.local

for WKS01 I joined it to domain amin.local.
Set up networking by going to ethernet, ipv4 and changing IP address adding them mannually.

IP address 10.0.5.160
Net: 255.255.255.0
DNS: 10.0.5.1
GAteway: 10.0.5.5

Got connection after that. 

Since all are domained joined, I was able to use admin username and passwd to add domains in WAC.

Once they are in, I was able to remote connect to each box on WAC.

Lab was fun.