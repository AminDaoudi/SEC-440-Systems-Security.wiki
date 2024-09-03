Notes: WEEK1

**Our focus this week - Availability. **

Why is availability important?

What are the threats to availability?

Some examples of harm caused by loss of availability?

Examples attacks caused by availability.

-Crowdstrike update
-2012, Aramco and Shamoon
-Samsam Ransomware and atlanta
-Sony Hack (The big one)

**Risk Analysis:**

Redundancy is expensive
Money Will run out before security problems do. Where do you
spend your money and allocate the time of your security staff(if you have one)?

Disaster recovery site options
-Hot $$$ Cold $ Ward $$

Disaster recovery means
- Data -Replication, Offsite Backup (cloud environment is not considered as a Offsite backup)
- Networks - High availability options, double
- People
    -Complex Issues here
     -Who goes to the backup site>
     - In a disaster, who really goes to the backup site
     - Who is actually Critical?

**Do Cloud providers and services fix the problem?**

Pros:



Cons:


Project 1- Network Redudancy

- Redundant VyOS Routers
  - The 2 routers can "Share" the same IPs so that if one fails, no reconfiguration or convergence is required.
  - VRRP (Virtual Router Redundancy Protocol) Will be used to make that happen.
  - Port Forwarding will also help meet the redundancy requirements.
Just for fun-setting uo 2fa for SSH on the web Server
We will cover VRRP as a topic for next week.


Notes: WEEK 2

- First Hop Redundancy Protocols: Concepts

**Default gateway limitations**
End devices are typially configured with a single default gateway IPv4 address.
 
**Router Redundancy**

One way to prevent a single point of failure at the default gateway is to implement a virtual router.
- Multiple routers are configured to work together to predent the illusion of a single router to the hosts on the lan.
-by shareing an ip address and mac address, two or more routers can act as a single virtual router
-the ipv4 address of the virtual router is configured as the default gateway for the workstations on specific IPv4 segment

**Router Redundancy(Cont.)**
A redundant protocol provides the mechanism for determaning which router should take the active role in forwarding traffic.
-it also determines when the forwarding role must be taken over by a standby router.

**Steps for router failover**
When the active router fails, the redundancy protocol transitions the standby router to the new active router role.

Virtual Router Redundancy Protocol (VRRP)
-Communicates using hello protocol
-One is elected as master router whereas all other routers in the backup router
-Master is elected by router with the highest priority.

**HSRP Priority and Preemption**

Project Notes:






