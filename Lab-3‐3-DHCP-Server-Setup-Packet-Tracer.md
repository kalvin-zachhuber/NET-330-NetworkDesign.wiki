Kalvin Zachhuber
Professor Ginter
NET-330
2-5-2025

In this lab we altered our existing packet tracer environment to include a DHCP server which would supply all of our VLANS with appropriate Ip addresses. TO do so, we created and worked iwth serverPool's within the DHCP server, as well as the ip helper command in order to get our DHCP requests across our router. 

[Link](https://champlain.instructure.com/courses/2409362/assignments/36295300) to my lab document

To create a pool, go to the DHCP service and fill in the following information, as seen below. 

![image](https://github.com/user-attachments/assets/b61cc2da-782a-429c-8c55-0f60cdf2e854)

We filled this information with pretty standard / common sense data, default gateway was the given VLANS router, and most other information was filled in using this chart for our network. 

![image](https://github.com/user-attachments/assets/d197d69b-c8fd-4a59-8124-5cc7ffc1b60f)


To use the **ip helper** command, we entered our routers CLI, and went to each interface to specify the correct DHCP server IP to request from, the commands looked like so

![image](https://github.com/user-attachments/assets/394ed926-3253-41f3-bec2-c0ce195fd61b)


Th
