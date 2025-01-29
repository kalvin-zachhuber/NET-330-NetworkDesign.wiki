Kalvin Zachhuber
Professor Ginter
Net-330
1-29-2025

[Link](https://champlain.instructure.com/courses/2409362/assignments/36295294) to lab document

In this lab, we created a network with multiple vlans to replicate a school with faculty systems, student systems, and computer labs, all able to communicate with one another across different VLANS. 

To configure access and trunk ports on a switch, go to the FA / GE port you wish to configure, switch from either access or trunk to whichever the situation calls for, and select the single port for access, or multiple ports for trunk you wish to route through that FA / GE.

We used a number of different commands and configurations to enable this, such as: 

**To Navigate Cisco Switch / Router CLI**

**ip routing** - will enable routing on multilayer switches

**configure t** - puts the cli in configuration mode

**interface vlan x** - enters the vlan configuration mode for the given vlan

**exit** - will put you back one layer when in the cli

**interface range FastEthernet 0/x-y** lets you configure multiple ports at one time

**switchport access vlan x** - defines the vlan for all ports in the range

**vlan xyz** - creates a vlan on the switch where xyz is the vlan id number




