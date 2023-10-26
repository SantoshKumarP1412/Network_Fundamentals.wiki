PART 1:
Construct an asynchronous communication (chat box session) between the clients Client-1 & Client-2.
Used two scripts server.py to serve data by sending an invitation to the client and client.py to
receive data on acceptance of the invitation. After accepting the invitation, both the server and client
share messages mutually.


A server script performs a sequence of functions such as socket (), bind (), listen (), and accept () to
communicate with the client.
1.	socket() – creates a socket using the address family, socket type and protocol
2.	bind() – binds the socket to the given address (hostname, and port number pair)
3.	listen() – enables a server to accept connections from the client(s)
4.	accept() – waits and accepts connection requests from the client(s)

A client script performs socket(), and connect() to communicate with the server.
The description
of each function used in the server script is given below:
5.	Socket () – creates a socket using the address family, socket type and protocol.
6.	Connect () – connects to a server socket at address.
 


Server.py:

```
import time, socket print("\nWelcome to Chat Room\n") print("Initializing	\n")
time.sleep(1)
s = socket.socket()
host = socket.gethostname()
ip = socket.gethostbyname(host) port = 1234
s.bind((host, port)) print(host, "(", ip, ")\n")
name = input("Enter your name: ") s.listen(1)
print("\nWaiting for incoming connections	\n")
conn, addr = s.accept()
print("Received connection from ", addr[0], "(", addr[1], ")\n") s_name = conn.recv(1024)
s_name = s_name.decode()
print(s_name, "has connected to the chat room\nEnter [e] to exit chat room\n") conn.send(name.encode())
while True:
message = input("Me : ") if message == "[e]":
message = "Left chat room!" conn.send(message.encode()) print("\n")
break conn.send(message.encode()) message = conn.recv(1024) message = message.decode() print(s_name, ":", message)

```

Client.py:

```
import time, socket, sys

print("\nWelcome to Chat Room\n") print("Initialising	\n")
time.sleep(1)
 
s = socket.socket()
shost = socket.gethostname()
ip = socket.gethostbyname(shost) print(shost, "(", ip, ")\n")
host = input("Enter server address: ") name = input("Enter your name: ") port = 1234

print("\nTrying to connect to", host, "(", port, ")\n") time.sleep(1)

s.connect((host, port)) print("Connected...\n")

s.send(name.encode()) s_name = s.recv(1024) s_name = s_name.decode()
print(s_name, "has joined the chat room\nEnter [e] to exit chat room\n")

while True:
message = s.recv(1024) message = message.decode() print(s_name, ":", message) message = input("Me: ")
if message == "[e]":
message = "Left chat room!" s.send(message.encode()) print("\n")
break s.send(message.encode())

```
 


Server.py Screenshot:

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/6069a82a-c36d-437f-99cc-6f87a9151ef5)

Client.py Screenshot:

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2bab71b4-8a82-440a-aabf-132827640c83)


Run a Wireshark/ TCPdump at the SPAN/Promiscuous network switch port and identify the communication between the communicating entities (Admin,
Client-1, Client-2).


Server to Client message and its port

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/3b4125a8-9956-44f5-926a-d42c4fd3b352)

Client to server message and its port

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f1ab6277-450b-4ccb-8561-f406556d0118)


The Client machines (Client-1 or client 2) and Admin machines are installed in different VMsor same. All the machines are interconnected
through a network switch with different IP addresses. The admin runs a program that generates 2048-bit RSA public and private keys for a Client that wants to communicate. Admin generates 2048-bit RSA public and private keys for Client-1 and Client-2. The private keys are distributed to client machines, and public keys are stored in a structure in the admin machine. When Client-1 wants to send a message to Client-2, it encrypts the messages with the public key of Client-2. Client-2 decrypts the message with its private key. A similar communication pattern from Client-2 to Client-1 needs to be maintained.

Server.py

```
import socket
import rsa

# Load public and private keys from files
with open("public.pem", "rb") as f:
    public_key = rsa.PublicKey.load_pkcs1(f.read())
with open("private.pem", "rb") as f:
    private_key = rsa.PrivateKey.load_pkcs1(f.read())

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = ('localhost', 54321)
server_socket.bind(server_address)
server_socket.listen(1)

print("Waiting for a connection...")

client_socket, client_address = server_socket.accept()
print(f"Connection from {client_address}")

while True:
    # Receiving message from client
    client_message = client_socket.recv(1024)
    print(client_message)
    client_message = rsa.decrypt(client_message, private_key)
    print("Client:", client_message.decode())

    # Sending message from server to client
    server_response = input("Server: ")
    client_socket.send(rsa.encrypt(server_response.encode(), public_key))

    if server_response.lower() == 'exit':
        break

client_socket.close()
server_socket.close()


```

Client.py

```
import socket
import rsa

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = ('localhost', 54321)
client_socket.connect(server_address)

# Load public and private keys from files
with open("public.pem", "rb") as f:
    public_key = rsa.PublicKey.load_pkcs1(f.read())
with open("private.pem", "rb") as f:
    private_key = rsa.PrivateKey.load_pkcs1(f.read())

while True:
    # Sending message from client to server
    client_message = input("Client: ")
    client_socket.send(rsa.encrypt(client_message.encode(), public_key))

    # Receiving message from server
    server_response = client_socket.recv(1024)
    print(server_response)
    server_response = rsa.decrypt(server_response, private_key)
    print("Server:", server_response.decode())

    if client_message.lower() == 'exit':
        break

client_socket.close()

```

Client to server to server to client 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/1e017083-7a67-4b37-9fd1-b1553bb8d012)

Wireshark Traffic
![WhatsApp Image 2023-10-25 at 16 17 34_12a378a1](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/59c7bc09-8521-431a-a05a-1d3e895f77b7)


RSA two way communication between 2 clients

Serv.py

import socket
import threading
import rsa

# generating the public key and the private key

public_key, private_key = rsa.newkeys(1024)

with open("public.pem", "wb") as f:
    f.write(public_key.save_pkcs1("PEM"))

with open("private.pem", "wb") as f:
    f.write(private_key.save_pkcs1("PEM"))

# Define the server host and port
HOST = '0.0.0.0'  # Use '0.0.0.0' to accept connections from any IP address
PORT = 12345

# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to the host and port
server_socket.bind((HOST, PORT))

# Listen for incoming connections
server_socket.listen(2)  # Allow up to 2 clients to connect

# List to hold client connections
client_connections = []

def handle_client(client_socket):
    while True:
        try:
            message = client_socket.recv(1024)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            plain_text = plain_text.decode('utf-8')
            if plain_text=='exit':
                    break
            if not message:
                break

            # Broadcast the message to all connected clients
            for connection in client_connections:
                if connection != client_socket:
                    with open("public.pem", "rb") as f:
                        public_key = rsa.PublicKey.load_pkcs1(f.read())
                    plain_text = rsa.encrypt(plain_text.encode(),public_key)
                    connection.send(plain_text)
        except ConnectionResetError:
            break

    # Remove the disconnected client from the list
    client_connections.remove(client_socket)
    client_socket.close()

while True:
    print("Server is listening for incoming connections...")
    client_socket, client_address = server_socket.accept()
    print(f"Accepted connection from {client_address}")
    client_connections.append(client_socket)

    # Create a new thread to handle the client
    client_thread = threading.Thread(target=handle_client, args=(client_socket,))
    client_thread.start()

cli.py

import socket
import threading
import rsa
# Define the server host and port
HOST = '192.168.219.133'  # Change this to the server's address
PORT = 12345

def receive_messages(client_socket):
    while True:

        try:
            message = client_socket.recv(1024)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            if plain_text =='exit':
                break
            print("\n")
            print(f"Received: {plain_text.decode()}")
        except ConnectionResetError:
            print("Disconnected from the server.")
            break

# Create a socket for the client
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to the server
client_socket.connect((HOST, PORT))

# Start a thread to receive and display messages
receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))
receive_thread.start()

# Send messages to the server
while True:
    with open("public.pem", "rb") as f:
        public_key = rsa.PublicKey.load_pkcs1(f.read())
    message = input("Enter the message to send : ")
    msg = message
    if message == 'exit':
        break
    else:
        message = rsa.encrypt(message.encode(),public_key)
        client_socket.send(message)
   
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d99cf2eb-dbbf-43a0-9e94-4e766594b9b2)


Wireshark Traffic 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f396ae0c-69ca-409a-80be-728f185605e1)

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/3d6244c3-1633-4b46-9d53-4e5f1d2a6ca0)

