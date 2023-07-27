1. "ipconfig" (Internet Protocol configuration) is a console application program of some computer operating systems that displays all current TCP/IP network configuration. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f82747fd-1cca-483b-8113-d7e6c0f9c1ee)

2. "ipconfig /all" it show all the information about your network adapter, you will need to use the /all parameter.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/929cf6dc-4941-40e8-9eba-2978d23f03a7)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/32884082-c377-4dbd-8223-d1a7a6c1e515)

3. "ipconfig /renew" orders your DHCP client to renegotiate an IP address lease with the DHCP server on your router.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/bada9ad8-77ff-4b80-850e-cb0178979298)

4."ipconfig /release" is executed to force the client to immediately give up its lease by sending the server a DHCP release notification.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/47545f16-7c38-4c45-9d90-d5b241c65a5e)

5. "ipconfig /flushdns" it clear any IP addresses or other DNS records from your cache
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/4c6ec12b-f1f5-44c0-91ce-bf4c6c44f253)

6. "ipconfig /displaydns"  shows the DNS resolver cache of your system
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8a92bc7d-9a99-4ebe-9f57-358a10683256)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/886d21fa-243f-4fe9-a87b-1724f3bcffab)

7. "ipconfig /registerdns" registers all DHCP leases and re-registers DNS names for all your system's network adapters.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f0266df0-d595-42e7-a6b4-8a3acc98027e)

8."ipconfig /showclassid Adapter"
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/23c7ea91-3167-4100-8801-67bee88b90fc)


9. "ipconfig /setclassid Adapter"
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/edd8a7ed-0b1d-4c29-bea3-466fc8735578)

10. "ipconfig /?" 

11. ping: used to troubleshoot connectivity, reachability, and name resolution. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/dca3edd7-e1d8-498a-905f-8482e9aeaa15)

   ping for not reachable address

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e39ad194-b7b1-4ea4-a8d1-7fdb643c4ae7)

12. tracert: it is used to find no. of hops to reach the destination host.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/995550b0-9890-437d-98d6-18e7d1379787)

13. nslookup: (also known as Name Server Lookup) Command Line utility helps to get the name server information of a particular host.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d070cc2e-87e3-4d64-8b1f-37d33d1525a1)

   nslook -type= A google.com  The A DNS Record usually holds a 32 bit IPv4 address, whereas the AAAA DNS Record holds a 128 bit IPv6 address.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/15417600-bfc6-4e3c-aa5e-0d94d7d1cc4b)

14. netstat: Network statistics  command is a networking tool used for troubleshooting and configuration, that can also serve as a monitoring tool for connections over the network. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f116d400-c118-420e-a7c9-20aa0427b7c5)

15.  netstat -a:  Display all active TCP connection.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f097b83d-1ea6-48a6-821e-3ae2a31cbbe9)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/a86a56ba-fa35-4d5b-857c-32eb8c332f72)

16. netstat -e: Display ethernet statistics  such as  number of byte and packet sent  and received.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e5980dc6-f26c-42db-8e72-780e3cb4c399)

17. netstat -n: it display address and port in numerical form

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/a67af88c-69d3-4b17-aa86-d316a73b117b)

18. netstat -o: display TCP connection and includes the process ID  for  each connection 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9e7bbb1f-8610-472b-9b2f-eaf4aacce5f1)

19. netstat -p: proto may be any  of the TCP UDP TCPv6 UDPv6

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/39494a02-c914-44a2-84fd-04197110554b)

20. netstat -s:

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/b940bf33-5d80-43b0-a86c-6505b5790305)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/1920821e-1171-4f08-8477-365a1f48bb97)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/4ff886e6-62cb-4630-8a8a-bc06da247c1f)

21.netstat -r: it display the content of IP routing table.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/26ee45de-20e6-44ba-aadd-b974ddfab79f)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c4a56b4d-4d35-48a0-bebe-5327e34ab75b)

22. arp -a  An ARP cache is a collection of Address Resolution Protocol entries that are created when an IP address is resolved to a MAC address.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f5f69233-de17-454f-82c0-4fc8267e2caf)










