TCP

a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c52e5e25-5858-4c89-b9f0-96720737c3bc)


b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/130f35c2-2bfe-46e4-9beb-019a87cc37a8)

c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

As per below screenshot: The Syn flag is set to 1 which indicates that this segment is a SYN segment. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c37e7a77-1eab-4c32-9492-31c6e94e2940)

d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

As per below screenshot : The sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN is 0. 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/cd4d10da-be43-4f7b-9d82-71c8a531f4aa)

e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/acd6a346-a60e-4e0a-a6e4-e6727cff93c4)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/767559f6-8360-4415-840f-0dbf3a3ede4b)

f. Plot the RTT graph using Wireshark.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/17f5b17e-a4a5-421c-a61f-13aece2fa720)

g. What is the length of each of the first six TCP segments (HTTP POST)?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/68707134-21a5-4f53-b913-17dfadf8d4f1)

h. Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?

NO retransmitted segments, For checking the retransmission status we check the iRTT Feild since they there is no change in the iRTT feild of any packet so we can say that there no packet retransmission.

i. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9897d5d9-3eb1-4e87-8ab3-0463d97b53e8)


UDP

j. Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/4878d24c-f33b-415f-bc57-e3f8e715acda)

k. By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2e65bff6-bd1e-4f65-bece-264b586d8e18)

l. The value in the Length field is the length of what? Verify your claim with your captured UDP packet.

 The length field specifies the number of bytes in the UDP segment (header plus data).

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c73fe75a-8f49-40f6-98ff-e993348d60f2)

m. What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.
The ip protocol number for UDP is 11 in hex and 17 in decimal value.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/58558d40-50ab-4461-ad79-85b13fc83902)

n. Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets

The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and conversely the destination port of the UDP packet sent by the host is the same as the source port of the reply packet.
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/03d14f49-3cfa-47bd-ae1c-63ad6c68e536)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/4c1703d4-0983-4bcb-af36-9c150a3ef3bb)

