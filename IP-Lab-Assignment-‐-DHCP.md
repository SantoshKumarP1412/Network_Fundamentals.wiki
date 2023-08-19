1. Perform the following steps to capture the DHCP traffic.
a) Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.

![WhatsApp Image 2023-08-19 at 11 42 50 AM](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/4186d5c0-516f-49c2-a5a7-5dbfc172df4f)

b) Start up the Wireshark packet sniffer.

![WhatsApp Image 2023-08-19 at 11 42 50 AM (1)](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/471d83ef-eec4-4064-95de-d33b815ed0e2)


c) Now go back to the Windows Command Prompt and enter “ipconfig /renew”.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/0e547d24-3d61-4cbc-a266-1e9ad79a9496)


d) Wait until the “ipconfig /renew” has terminated. Then enter the same
command “ipconfig /renew” again.

![WhatsApp Image 2023-08-19 at 11 42 49 AM](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/152b7f14-fb28-49a5-b76e-2eddd3c71e18)


e) When the second “ipconfig /renew” terminates, enter the command
“ipconfig/release” to release the previously-allocated IP address to your
computer.

![WhatsApp Image 2023-08-19 at 11 42 50 AM](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/a63d64ce-572c-4e83-995f-9b00970e74b4)

f) Finally, enter “ipconfig /renew” to again be allocated an IP address for your
computer.

![WhatsApp Image 2023-08-19 at 11 42 53 AM](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/33b380fd-33e4-4e3d-979f-55839250a177)

g) Stop Wireshark packet capture.

2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer
the following questions.
a) Are DHCP messages sent over UDP or TCP?

The DHCP messages are sent via UDP.

<img width="1440" alt="Screenshot 2023-08-18 at 10 45 13 PM" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2cc7a3b5-fde3-4415-a89f-495a89c71bd3">

b) Draw a timing datagram illustrating the sequence of the first four-packet
Discover/Offer/Request/ACK DHCP exchange between the client and server.
For each packet, indicated the source and destination port numbers.

<img width="1440" alt="Screenshot 2023-08-18 at 10 53 33 PM" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e8db683a-08e5-4b98-82ae-d2017f1ceb93">

c) What is the link-layer (e.g., Ethernet) address of your host?

<img width="1437" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/4e58b2ef-12e2-4806-9956-09e45d8a4572">

d) What values in the DHCP discover message differentiate this message from
the DHCP request message?

<img width="1438" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/7b58a7ac-eeea-4e98-8f6f-11c31192d4d1">

e) What is the value of the Transaction-ID in each of the first four
(Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/ed8317ca-3fa9-45f7-a864-150ff880ec49">

f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.
<img width="1437" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f68d710a-ebc0-4523-a04f-6d3719278bb7">

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/37f71860-1a0a-472f-b2a9-dbaf270e6199">

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/28e750f9-0655-4e07-85bf-d4e21aa1ca95">

<img width="1432" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/a5040480-2125-4ae9-8206-430880c428e9">

g) What is the IP address of your DHCP server?

<img width="1437" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/ed0ac311-d464-44d3-b48a-fd6083f0e11e">

h) What IP address is the DHCP server offering to your host in the DHCP Offer
message? Indicate which DHCP message contains the offered DHCP address.

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2f263605-8399-45c5-90ba-208590c1155b">

i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

<img width="1437" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e1b0d60f-a566-4b27-a062-efbda2461532">

j) Explain the purpose of the router and subnet mask lines in the DHCP offer
message.

<img width="1438" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c9b31f31-ce44-4132-a241-bb2ec71b8a2f">

k) In the DHCP trace file, the DHCP server offers a specific IP address to the
client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/fd822f5d-b162-4181-9486-814639998bd7">

l) Explain the purpose of the lease time. How long is the lease time in your experiment?

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/03b1ae8d-ccda-4910-a01b-a77815bc71ad">

m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

The DHCP release message ends the users lease. Yes it does issues acknowledgement of the receipt and if it lost it will just continue to run until  the lease expire.
 
n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.

<img width="1439" alt="image" src="https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d27582db-845c-4b75-acb9-410e4a1ef386">
