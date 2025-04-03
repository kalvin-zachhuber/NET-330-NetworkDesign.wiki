Kalvin Zachhuber
Professor Ginter
NET-330
4-3-2025

In this lab, we used access lists as methods of allowing and denying access' to different services and machines. 

## To configure a standard ACL, do the following:

On the router relevant to your ACL, run: 

**`enable`**

**`conf t`**

**`access-list (number of ACL) deny (IP RANGE YOU WISH TO BLOCK) (WILDCARD MASK)`**

For Example:

**`access-list 10 deny 192.168.10.0 0.0.0.255`**

This rule would block all traffic from the 192.168.11 network from reaching the interface we would then apply this to

**`access-list 10 permit any`**

This rule would allow any traffic that doesnt come from the 192.168.11 network

**`interface (name of interface connected to the machine / service you are restricting traffic from`**

Example: **`interface Serial 0/0/0`**

**`ip access-group 10 in`**

This would apply our access-list 10 to any inbound traffic coming from Serial 0/0/0

To configure an Extended ACL, do the following:

For this example, we will be blocking any form of traffic other than mail (SMTP) from accessing our mail server, to do so, we will again run the following: 

**`enable`**

**`conf t`**

**`access-list 101 permit tcp any host (IP of Mail Server) eq 25`**

Eq 25 corressponds to the port / process our mail server will use, by allowing port 25, we allow for SMTP , or sending mail

**`access-list 101 permit tcp any host (IP of Mail Server) eq 110`**

Eq 110 responds to the port for POP3, the protocol for receiving mail

**`access-list 101 permit tcp any host (IP of Mail Server) eq 142`**

Eq 143 responds to the port for IMAP, the protocol for email sync

**`access-list 101 deny ip any host 192.168.20.200`**

This command will block any other method of traffic attempting to reach our Mail Server

Finally, we would connect this Extended ACL to the interface that goes from our router we are configuring, to the network the mail server is on.

**`interface (Name of Interface)`**

**`ip access-group 101 in`**


Be careful for the order your ACL commands are inserted, if a rule for allowing any IP address' is above a rule that deny's IP's, they will be allowed through before they can be turned away. 