# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP

## server code
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("ARP Server is waiting...")
c, addr = s.accept()
print("Connected to client:", addr)

arp_table = {
    "192.168.1.1": "AA:BB:CC:DD:EE:01",
    "192.168.1.2": "AA:BB:CC:DD:EE:02",
    "192.168.1.3": "AA:BB:CC:DD:EE:03"
}

ip = c.recv(1024).decode()
print("Received IP Address:", ip)

mac = arp_table.get(ip, "MAC Address not found")

c.send(mac.encode())

c.close()
s.close()
```

## client code
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

ip = input("Enter IP Address: ")

s.send(ip.encode())

mac = s.recv(1024).decode()

print("MAC Address:", mac)

s.close()
```

## Output - ARP

## server
<img width="562" height="94" alt="694365540-2944b314-e458-4605-9ae1-81e4beacea53" src="https://github.com/user-attachments/assets/f7a89ca5-865e-4041-bf12-5f774b33fa25" />

## client
<img width="564" height="95" alt="694366773-a6c58dc7-b982-438a-9829-d4c63c055542" src="https://github.com/user-attachments/assets/6a42a828-630b-4672-bf2f-b2d950f83f5d" />

## PROGRAM - RARP

## server code
```
import socket

s = socket.socket()
s.bind(('localhost', 8001))
s.listen(1)

print("RARP Server is waiting...")
c, addr = s.accept()
print("Connected to client:", addr)

rarp_table = {
    "AA:BB:CC:DD:EE:01": "192.168.1.1",
    "AA:BB:CC:DD:EE:02": "192.168.1.2",
    "AA:BB:CC:DD:EE:03": "192.168.1.3"
}

mac = c.recv(1024).decode()
print("Received MAC Address:", mac)

ip = rarp_table.get(mac, "IP Address not found")

c.send(ip.encode())

c.close()
s.close()
```

## client code
```
import socket

s = socket.socket()
s.connect(('localhost', 8001))

mac = input("Enter MAC Address: ")

s.send(mac.encode())

ip = s.recv(1024).decode()

print("IP Address:", ip)

s.close()
```

## Output - RARP

## server
<img width="578" height="118" alt="694370098-44fefcd2-590e-4714-997f-9a5ce2602c80" src="https://github.com/user-attachments/assets/b703d45a-7e3b-49e4-a93b-5c35f22766c7" />

## client
<img width="572" height="97" alt="694370847-b02eb2c8-1d8a-4367-ad62-d32021ca3f12" src="https://github.com/user-attachments/assets/96a7e13d-18ef-441d-9dd1-139689a7a2ce" />

## Result

Thus, the python program for simulating ARP protocols using TCP was successfully executed.
