Kalvin Zachhuber
Professor Ginter
NET-330
3-20-2025

In order to configure OSPF on routers in Packet tracker, execute the following:

On all routers within an area, first: 

**router ospf 1**

**network "ip of network addr router is connected to" "wildcard mask" area "number of area"

EXAMPLE

**router ospf 1**
**network 10.17.1.20 0.0.0.25 area 0**

You would follow this method for all routers involved within the area, and they would then be able to ping. 