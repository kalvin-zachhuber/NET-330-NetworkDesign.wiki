Kalvin Zachhuber
Professor Ginter
NET-330
3-31-2025

In This lab, linked below, we configured BGP on our challenge network. To configure BGP in cisco packet tracer, do the following. 

[Link](https://docs.google.com/document/d/1ST2v7HGegSIiTxT6INmFLbKzBtZKickDSJ1s2pVveiw/edit?usp=sharing) to my Submission Document

Screenshot of my lab guidelines

![image](https://github.com/user-attachments/assets/540ff3f9-dd70-496d-b22f-e3b7cdb05526)

BGP is extremely simple to set up based off of these guidelines, follow the given example, In the screenshot below, to set up a BGP connection between any of the two routers below, enter the given commands: 

![image](https://github.com/user-attachments/assets/7ff3b0ee-d2c0-4758-878c-a8b1bbe3786a)

To create a connection between out VERMONT ISP and PACIFIC ISP we will first, go on each respective router, and inser there BGP AS using: 

**router bgp AS_Number_for_Router (1010 for the VERMONT ISP)**

We do the same on the Pacific ISP

**router bgp AS_Number_for_Router (2054 for the Pacific ISP)**

We then alert the two of each other with:

**neighbor IP_of_Adjacent_Router (192.168.1.2 for the Pacific ISP)**

We do the same on the Pacific ISP

**neighbor IP_of_Adjacent_Router (192.168.1.1 for the Vermont ISP)**

Finally, we have each router advertise the networks they have within their AS, on the Vermont ISP:

**network 192.168.1.0 mask 255.255.255.252**
**network 192.168.2.0 mask 255.255.255.252**

And on the Pacific ISP:

**network 192.168.1.0 mask 255.255.255.252**
**network 192.168.4.0 mask 255.255.255.252**
**network 192.168.3.0 mask 255.255.255.252**

The two routers would then be able to communicate, to add other routers, follow the same format. 