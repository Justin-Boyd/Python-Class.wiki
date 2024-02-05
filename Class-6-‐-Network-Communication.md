# Creating a Server Socket

## Sockets

* The endpoint of a connection between two communicating parties
* Consists of an IP address, communication protocol, and port

## Import Socket Library

```
import socket
```

* The socket library is part of Python’s standard library.
* The library allows creation of sockets for connection and listening purposes.
* The library includes many functions and variables.

## Creating a Socket – Server Side

```
import socket
new_socket = socket.socket()
```

* To create a new socket, the socket library must first be imported.
* The library includes a method called socket that accepts two variables.

## Setting a Server IP Address and Port

```
import socket
new_socket = socket.socket()
new_socket.bind(("0.0.0.0", 50000))
```

* The socket requires binding to an IP and port.
* The information is passed as a tuple.
* Without the binding, the socket will not be able to accept connections.

## Server Connection Limit

```
import socket
new_socket = socket.socket()
new_socket.bind(("0.0.0.0", 50000))
new_socket.listen(4)
```

* A connection amount limitation can be set.
* The number of connections is represented by an integer.
* The amount of allowed connections must be carefully considered.

## Accepting Connections

```
import socket
new_socket = socket.socket()
new_socket.bind(("0.0.0.0", 50000))
new_socket.listen(4)
conn, addr = new_socket.accept()
new_socket.close()
```

* Two objects are returned when a connection is accepted: a socket and an IP address.
* A connection should be closed when the communication ends.

## Connection Check

![Connection Check](https://github.com/Justin-Boyd/Python-Class/blob/main/Images/Connection%20Check.png)

* Each new socket should be tested.
* The netcat tool can be used to test the connection.
* The tool acts as a client connected to the server.

# Creating a Client Socket

## Creating a Socket: Client Side

```
import socket
new_socket = socket.socket()
```

* The first steps are similar to the server side.
* The library is imported, and the object is created.

## Establishing a Connection

```
import socket
new_socket = socket.socket()
new_socket.connect(("10.0.0.5", 50000))
new_socket.close()
```

* Next, the client needs to establish a connection.
* The connection requires parameters similar to the binding.
* Just like with the server side, the connection must be closed when communication ends.

## Connection Error Handling

```
import socket
new_socket = socket.socket()
try:
new_socket.connect(("10.0.0.5", 50000))
except:
print("The connection was refused")
new_socket.close()
```

* A client cannot connect to a non-existing server.
* If it tries, an exception will be raised, and the program will be terminated.
* The error can be handled by a try & except block.

## Client to netcat: netcat Side

![Client to netcat: netcat Side](https://github.com/Justin-Boyd/Python-Class/blob/main/Images/Client%20to%20netcat%20netcat%20Side.png)

* netcat can also act as a server to test clients.
* It is configured to listen to incoming connections.

# Sending Data

## How Data Is Sent

```
import socket
new_socket = socket.socket()
new_socket.connect(("10.0.0.5", 50000))
new_socket.send("Hello from the other side".encode())
new_socket.close()
```

* Data sent between a client and server must be encoded.
* Encoding is required because a socket can only accept bytes.

## Sending Data to netcat

![Sending Data to netcat](https://github.com/Justin-Boyd/Python-Class/blob/main/Images/Sending%20Data%20to%20netcat.png)

* The netcat server decodes the message.
* netcat accepts a connection and then prints the client’s message.

## Receiving Data: Server Side

```
import socket
new_socket = socket.socket()
new_socket.bind((“0.0.0.0", 50000))
new_socket.listen(4)
conn, addr = new_socket.accept()
data = conn.recv(2048).decode()
print(data)
new_socket.close()
----------------------------------------------------------
Hello from the other side
Process finished with exit code 0
```

* Python’s socket can also accept data from a client.
* A byte limitation (buffer) needs to be set for all data received.
* The accepted data must be decoded to get the human-readable representation.

## Receiving Data: Client Side

```
import socket
new_socket = socket.socket()
new_socket.connect((“10.0.0.5", 50000))
data = new_socket.recv(2048).decode()
print(data)
new_socket.close()
----------------------------------------------------------
Hello from server
Process finished with exit code 0
```

* A server typically also sends data to clients.
* Clients receive the data similarly to how the server receives data.

## Sending Large Data

```
import socket
try:
mysocket = socket.socket()
mysocket.bind(("0.0.0.0", 1334))
mysocket.listen(1)
c, addr = mysocket.accept()
buffer = 5
data = ""
while True:
packet = c.recv(buffer)
parsed = packet.decode()
data += parsed
if len(packet) < buffer:
print("All the data has been received successfully.")
print("Full data -> {}".format(data))
break
===================================================================================
<Output in here>
All the data has been received successfully.
Full data -> Hello, I’m the client.
Process finished with exit code 0
===================================================================================
```

* Data sent to the server is limited to 2,048 bytes.
* If a message is more than 2,048 bytes, it will be divided into smaller parts.
* A packet length of less than 2,048 means all the data was transferred.

# Echo Communication

## Echo Server Communication

```
import socket
try:
mysocket = socket.socket()
mysocket.bind(('0.0.0.0’, 50000))
mysocket.listen(1)
print("waiting for connection...")
c, addr = mysocket.accept()
print("client that connected details are -> {}".format(addr))
while True:
sendData = input("message to client : ")
c.send(sendData.encode())
if sendData == "exit":
c.close()
break
rcvData = c.recv(1024).decode()
print("message from client : {}".format(rcvData))
if rcvData == "exit":
print("connection as closed by user".encode())
c.close()
break
except Exception as e:
print(e)
```

* A chat can be established between the client and server.
* while true will run as long as a connection is active.
* The response will be displayed on the console.

## Echo Client Communication

```
import socket
try:
mysocket = socket.socket()
mysocket.connect(('127.0.0.1’, 50000))
print("connection establish...")
while True:
serverData = mysocket.recv(2048).decode()
print("message from server : {}".format(serverData))
if serverData == "exit":
print("connection as closed by server")
mysocket.close()
break
sendData = input("message to server : ")
mysocket.send(sendData.encode())
if sendData == "exit":
print("connection as closed by client")
mysocket.close()
break
except Exception as e:
print(e)
```

* The client connects to the IP address of the server.
* When a connection is established, the server sends data to the client.
* When the client gets the data, it sends data back to the server.