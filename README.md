# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
client.py
```
import socket 
s=socket.socket() 
s.connect(('localhost',8000)) 
while True: 
    msg=input("Client > ") 
    s.send(msg.encode()) 
    print("Server > ",s.recv(1024).decode())
```
server.py
```
import socket 
s=socket.socket() 
s.bind(('localhost',8000)) 
s.listen(5) 
c,addr=s.accept() 
while True: 
    ClientMessage=c.recv(1024).decode() 
    print("Client > ",ClientMessage) 
    msg=input("Server > ") 
    c.send(msg.encode())
```


<img width="1920" height="1080" alt="594654600-ade6ef45-b0ac-43a6-9537-318a5dd44d72" src="https://github.com/user-attachments/assets/f901c598-f071-45b6-8024-90c9dad515a5" />

## OUTPUT


<img width="1051" height="221" alt="594654930-a0521fe4-9b94-47ab-8fde-0db5d2a0f9b1" src="https://github.com/user-attachments/assets/51d8a8f7-f57a-4dda-9d4d-2ba4863d2840" />


<img width="1061" height="212" alt="594655175-7d9a098a-a98b-4a31-8551-1dad8aa00a4f" src="https://github.com/user-attachments/assets/296c8b9a-3cf0-4906-b109-c8a5b953ce8f" />


## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
