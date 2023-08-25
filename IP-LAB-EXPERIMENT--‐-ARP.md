1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.
=============================================================================================================

a. What is the 48-bit Ethernet address of your computer?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c626ef56-e7d5-41d4-8aa8-74350ea9fe6f)

b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/7a5bd60f-ce59-4139-b84f-65428e7abc14)

The 48 bit destination address in the Ethernet frame is 00:06:25:da:af:73 which is also the address of the router/gateway.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2e1c9a07-8787-4c4c-a7a2-e80fe8da0c18)

No this is the address of the router/gateway to which the source computer is sending the request.From there it gets transferred to the destination computer.

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/3446c614-517f-480b-a35f-19af5b33ff39)

The upper layer corresponds to the network layer as per the type field.

2.Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.
====================================================================================================================================

a. What is the value of the Ethernet source address?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c663093e-c417-4e2d-9650-20a7dba13114)

b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9232064b-556c-486b-9fdb-40f544b4f0ff)

Yes it is the ethernet address of our computer.

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2a118bae-0cd8-400f-ab1a-6021d5e9e4b8)

3. Answer the following questions based on the contents of the ARP Request packets.
==================================================================================

a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/dd00da9e-9548-4777-82fa-c84a6cb88e33)

b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d4570967-ae63-4056-a805-c5572e341b09)

c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8256ebb5-575c-4741-8abf-a87e8651f6b8)

The ARP opcode field begins 20 bytes from the very beginning of the Ethernet frame. On clicking the OPCODE field, we see the hex values 20-21.

d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/5f39412d-2c77-488a-8d05-20046edb7ba9)

e. Does the ARP message contain the IP address of the sender?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f6d9fef0-47c0-41fb-bbdb-ab02b9d0d57b)

f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/0c956669-493e-4c68-8eae-ee5c78383f03)

4. Answer the following questions based on the contents of the ARP Reply packets.
================================================================================
a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/ccb77eac-2b6d-41d5-a631-e03f8051de41)

It begins at 20-21 st field.

b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/cda444fc-9323-4cf8-a7e0-65e3f772a96e)

The value of the OPCODE field within the arp payload in response packet is 2

c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/b2f96e8d-248c-4cb1-9208-9ccd5f388aff)

Yes because we can confirm that this packet contains the answer since it contains sender's IP field.

d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/963ce5de-0243-4497-aff9-e0ca9ee43d27)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d17f44ae-366e-4add-88e3-2667dd582aec)


e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

There is no response for the second ARP request packet because ARP request packet is a broadcast message and the arp response is unicast . So the system which has the ip that is queried by the server will send a unicast response packet back to the router. So since the traffic is captured from this system which has the ip .105,we are not able to see the reply arp packet which is sent back.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f7682898-fd1c-4c28-9d7b-f569ab7da22c)

since our ip is .105 and the sender ip is .104 and .104 gets its reply only from .117 .




