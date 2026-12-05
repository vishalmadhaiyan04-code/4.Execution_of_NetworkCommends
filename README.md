# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>

## Client 
```
import socket
s = socket.socket()
s.connect(('localhost', 8000))

while True:
    ip = input("Enter the website you want to ping: ")
    if ip.lower() == 'exit':
        break

    s.send(ip.encode())

    result = s.recv(4096).decode()
    print("Ping Result:", result)

s.close()
```
## Server
```
import socket
from pythonping import ping

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

while True:
    hostname = c.recv(1024).decode()

    if not hostname:
        break

    try:
        result = ping(hostname, verbose=False, count=1)
        c.send(str(result).encode())

    except Exception:
        c.send("Not Found".encode())

c.close()
s.close()
```
## ping
```
from ping3 import ping

website = "google.com"
total_time = 0
count = 5
successful = 0

print("Pinging", website, "...\n")

for i in range(count):
    response = ping(website, timeout=2)

    if response is not None:
        print(f"Reply {i+1}: {response * 1000:.2f} ms")
        total_time += response
        successful += 1
    else:
        print(f"Reply {i+1}: Request timed out")

if successful > 0:
    average = (total_time / successful) * 1000
    print("\nAverage ping time:", round(average, 2), "ms")
else:
    print("\nWebsite is unreachable")
```

## Output

<img width="1496" height="1078" alt="image" src="https://github.com/user-attachments/assets/140427e0-9e7b-499f-aee0-75401a84a9e5" />

<img width="1522" height="1078" alt="image" src="https://github.com/user-attachments/assets/0a4f7c89-10d3-4f8f-b03c-78d443b008d5" />

<img width="1502" height="1078" alt="image" src="https://github.com/user-attachments/assets/c14a93dc-2a98-4d64-b71f-e605687cc5b9" />

## Result
Thus Execution of Network commands Performed 
