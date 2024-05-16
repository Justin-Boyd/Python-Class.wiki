# Server side

```
import socket

server_socket = socket.socket()
server_details = ("127.0.0.1", 1334)
server_socket.bind(server_details)
server_socket.listen(1)
print("Waiting for a connection...")

while True:
    client_socket, addr = server_socket.accept()
    print(addr)
    client_message = client_socket.recv(1024).decode()
    echo_message = "Hello, " + client_message
    client_socket.send(echo_message.encode())
    client_socket.close()
```

# Client Side

```
import socket

my_socket = socket.socket()
server_details = ("127.0.0.1", 1334)
my_socket.connect(server_details)
send_data = input("What is your name? ")
my_socket.send(send_data.encode())
server_response = my_socket.recv(1024).decode()
print(server_response)
my_socket.close()
```