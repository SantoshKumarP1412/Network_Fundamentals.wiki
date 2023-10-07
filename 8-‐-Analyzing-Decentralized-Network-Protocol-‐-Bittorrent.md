1.Download the BitTorrent software from the given link https://www.bittorrent.com/. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/eea31527-eca2-4fa1-a335-0223e525ed7c)

2.Then download any one Torrent file and then save it onyour device. 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f9ee70ed-7399-4cbb-8c72-15cfb1850052)
3.Open Wireshark in the background by choosing the appropriate interface.

![WhatsApp Image 2023-10-07 at 23 16 38_4b38a96a](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9e96f2f1-c71a-48d9-b911-65e570ad7efb)
4.Then open your torrent file and start the download at least 20%. Stop the capture and document the answers tothe following questions:

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/85cefa97-608c-4305-b5dd-1d45dde1f5ef)

a.Give a detailed study about the working of BitTorrent in your downloading scenario.
b.Working of BitTorrent.

The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to
download/upload the file.
The tracker server responds with a list of peers and seeds who are currently sharing the file or
downloading it.
The downloading peer selects a few peers from the list and establishes connections with them.
The downloading peer requests specific pieces of the file from the connected peers.
Peers respond by sending the requested pieces to the downloading peer.
While downloading, the peer also starts uploading the pieces it has to other peers.

c.Protocol LevelAnalysis.

Handshake: Initiating communication, peers exchange handshake messages containing protocol
identifiers, info_hash, and peer_id. Keep-Alive: Empty message sent to maintain the connection. 

Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to
specific peers.
Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has.
Have: Sent when a peer has downloaded a specific piece.
Bitfield: Indicates which pieces a peer has.
Request: Sent to request a specific piece from another peer.
Piece: Contains a piece of the file requested by another peer.
Cancel: Sent to cancel a request previously made.
Port: Sent by a peer to inform about its listening port for incoming connections

d.Tracker’s status.
![WhatsApp Image 2023-10-07 at 23 37 16_44b95bff](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/41d367b4-1099-4c2e-b2f2-ea95e5bb8494)

e.DHT status
f.Identify other peers involved in the communication 

![WhatsApp Image 2023-10-07 at 23 37 15_c251aaca](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/1519c698-3e78-46da-81eb-d8ace19ad77c)

g.Try to identify the name of the file downloaded.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/11c2be0c-52b0-4ca4-b6e6-2ca949629881)

5.Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e952dbc2-adf6-48c6-8e2c-bdc1434c08ba)

6.Afterthe Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic

Downloading involves more varied requests for different pieces of the file.
Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is
usually more consistent