Notes:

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
