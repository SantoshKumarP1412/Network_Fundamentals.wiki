
1. Ping: PING is a network utility used to test the connectivity and reachability of a device or host on an Internet Protocol (IP) network.
 
   a)Use ping on google.com and document your results on the output you received. [Find the IP  address, Time to live value, and round-trip time value from 
     the results you got]. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/408d113c-c2c6-4e3c-9552-3be6436e417e)

               
   b)By default, ping will send 4 packets to check the details, here you must send 8 packets to 
     check the output over google.com. Explain the purpose of doing it. 

    
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/96435ad7-c907-4e51-b7e1-5163786e6202)

   c) Ping your local host. Explain the purpose of doing it.

      Checking connectivity: Ping is commonly used to ensure that a networked device or server is reachable and connected to the network. If the host 
      doesn't respond to the ping, it might indicate a network issue or that the host is down.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/dae044d4-ff6e-4e02-ac4a-bb9d76588aa4)

2. Traceroute Command: Three important things which useful for us.

    Path Tracing: Traceroute/tracert displays the path that network packets take from your device to the destination host.
    Round-Trip Times: Both traceroute and tracert provide information about the round-trip times (RTTs) for each hop.
    Host Information: Traceroute/tracert often tries to resolve the IP addresses of the intermediate hops into hostnames.

  a) Try tracert over google.com

 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d1d07662-de12-453f-b11e-774388accf2a)

   b) Type tracert -d google.com

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/0f582153-e61d-42b1-8899-dde3906657ed)

  How many hops is your machine away from google.com?

   13

  Wait for a while and execute the same command again. Is the output the same as the first time? Observe and compare the difference and explain the 
  reason.

  No. One reason for having different output could be that the google.com server could be using Load Balancing and the second request receives a response 
  from a different server.

3.

   a) Use netstat to display information about the routing table.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/b1e05d89-c35b-469f-82e9-8a2df549cedd)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9eedb32a-8082-4518-b2db-96b5f3881cd6)


   b) Use netstat to display about ethernet statistics.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/222466e7-5b5c-43e5-ae5f-b32ce2ad4bd5)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/cc113084-3092-4966-b734-2f7d91f2b511)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/225e4b55-d3b8-41bb-8778-a9a057211af9)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/eea255f7-870a-4117-ae6d-8fa74ecd6c71)

4. What is the purpose of NSLOOKUP?
   
   The purpose of NSLOOKUP (Name Server Lookup) is to query the Domain Name System (DNS) to obtain information about domain names, IP addresses, and 
   other DNS-related information

   a) Use nslookup to find out the internet address of the domain amrita.edu.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/31357c13-7819-4443-b126-6a3ce4c24760)

   b) What is the mail exchanger for the domain google.com.
 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/656044fc-3416-40fc-9a29-ac22fa02b4b6)
 
   c) What is the name server for amrita.edu.


![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/a94f6797-77cf-4989-95c0-0ff11726777a)


5. What is ARP and RARP?

Address Resolution Protocol (ARP):
ARP is used to resolve or map an IP address (network layer address) to a MAC address (data link layer address) on a local network. 


Reverse Address Resolution Protocol (RARP):
RARP is a less commonly used protocol that serves the opposite purpose of ARP. It is used to resolve or map a MAC address to an IP address.

   a) Use arp command to find the gateway address and host systems hardware address.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/056d8868-4aba-4293-9832-586625dcc456)

   b) How do you find the arp entries for a particular interface?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/722a3557-eb56-4ccd-b7e2-48fdd79535d2)

   c) How do delete an arp entry?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e425dff4-596c-4e58-adf0-d577ca54a951)

   d) How do you add and arp entry in arpcache?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/5a3761f2-8c21-4da7-ba13-96ea9a4abc6f)

6. TCPDUMP tool: TCPDUMP is a powerful command-line packet analyzer tool used to capture and analyze network traffic in real-time.

    a)Using tcpdump, get the information about the general incoming network traffic with domain names.
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f582a89b-a8a0-4c32-8368-dad13535dbb0)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8fd3811c-a44e-430e-b997-68c5c3190c5a)


    b) Using tcpdump, get the information about the general incoming network traffic with ip address on specific interface. 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/59f7b92a-80a9-4adf-b38d-a535edc4b5cf)
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/277baa41-2995-4ccd-9049-d1ddf33af884)

7. Wireshark

    1)You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information 
      might transferred in it. Analyze the traffic file.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d812d87e-0df4-4120-8aa0-1fe4df8b2269)

     a) Find the data transferred.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/31c542ee-bff7-4338-b2ab-d67a66d72760)

     b) Find the source and destination IP of that log.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/11e5f5aa-0e22-465e-a044-202eaf2ea56a)

     c) Find the Data length (Bytes) and verify the checksum status on destination.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8f55b574-24b0-4af5-bd31-bf1c8948dd85)

2. Now you have found that some kind of file has been downloaded by insider in
   unencrypted web traffic. 

    a) Find the name and type of file.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/a2b413e3-baca-4d64-82b7-1a0e08c3f5f2)

    b) Export that file from that web traffic, then analyze the file for any secret information.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d7c5acd3-40a1-4381-a402-505e8dc4f30a)

    c) Find the hostname in which the file is stored.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/0f8d6be5-588b-47c8-9a83-aa627d5c6a5e)

3. 

    a) Analyze the traffic and find those conversations and extract the sensitive information in it.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8ae7ab9c-160f-4900-ac26-55e109b9ac49)

     b)Find the call-ID when the status of the call is ringing

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e15feacc-49f6-461d-bc4e-6df0915822d4)

4.  On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic 
    and find the details about native Bluetooth adapter

 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8710866a-208a-457b-8433-df3a07bd2113)
    
     a) Analyze the captured WPA handshake from this traffic and report in detail about it to your administrator

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/48e6b392-4343-4ac4-b790-edcdedd7e169)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/510dc082-5e10-4a1c-a5bb-3da6b681a28b)

     b) Geo locate all the endpoint of wireless devices

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e435a9f3-5cb8-484c-afe2-20bb24125868)

     c) Analyze the protocol level information transfer between wireless devices.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/cc3d64d8-0b72-4bf3-b842-c642655d5163)

Correction 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/437d1e33-1765-4051-8175-92cb93ac9607)








  





               
