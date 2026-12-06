# 3a-CREATION-FOR-ECHO-CLIENT-AND-ECHO-SERVER-USING-TCP-SOCKETS

# Name: Joshna.M
# Reference Number: 212225230118

# AIM:
To write a python program for creating Echo Client and Echo Server using TCP Sockets Links.

# ALGORITHM:
 1. Import the necessary modules in python
 2.Create a socket connection to using the socket module.
 3. Send message to the client and receive the message from the client using the Socket module in server .
 4. Send and receive the message using the send function in socket.

# PROGRAM:
**1. Server Program (server.py)**
```
import socket
s = socket.socket()
s.bind(('localhost', 8002))
s.listen(5)
print("Server is waiting for connection...")
c, addr = s.accept()
while True:
    ClientMessage = c.recv(1024).decode()
    if not ClientMessage:
        break
    c.send(ClientMessage.encode())
c.close()
s.close()
```
**2. Client Program (client.py)**
```
import socket
s = socket.socket()
s.connect(('localhost', 8002))
while True:
    msg = input("Client > ")
    if msg.lower() == "exit":
        break
    s.send(msg.encode())
    print("Server > ", s.recv(1024).decode())
s.close()
```
# OUPUT:

<img width="1542" height="307" alt="image" src="https://github.com/user-attachments/assets/ba129f33-e9a3-486a-8930-45fcd4c7ac95" />

# RESULT:
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links was successfully created and executed.
