## Why is this topic Important?
- It is very important to know how a port works because we will be turning then on and off and you need to start memorizing which ports go to specific things to make your job easier if someone is malfunctioning.

## What is a port? Describe it with an analogy that would help a family member understand.
- A port, in the context of computers and networking, is like a virtual gateway that allows different programs or devices to communicate with each other. Think of ports like doors in a house when the door is shut you cannot enter a room so traffic would be cut off, a port does the same thing it lets traffic in or doesn't. 

## What does a port scanner send to a port to check the current status?
- A port scanner sends a series of messages or requests to a range of ports on a target system to determine which ports are open, closed, or filtered.

## When a port scanner sends a request to connect, what are the three possible responses? Describe them.
* SYN - The initiating device sends a SYN packet to the target device, indicating its intention to establish a connection.
* SYN-ACK - If the target port is open and available, the target device responds with a SYN-ACK packet, acknowledging the request and indicating its readiness to establish a connection.
* ACK - Finally, the initiating device sends an ACK packet to confirm the establishment of the connection.

## What is the difference between TCP and UDP?
- The choice between TCP and UDP depends on the specific requirements of the application. If reliable and ordered data delivery is essential, TCP is usually preferred. If low latency and quick transmission are more important, UDP may be the better choice.

## List and describe the ports used for the following:
* Telnet - Port 23, Telnet is a protocol used for remote terminal connection
* SSH - Port 22, SSH provides a secure way to access a remote computer over an unsecured network.
* DNS - Port 53, DNS is used to translate human-readable domain names into IP addresses.
* SMTP - Port 25, SMTP is a protocol for sending email messages between servers.
* HTTP - Port 80, HTTP is the foundation of data communication on the World Wide Web.
* HTTPS - Port 443, HTTPS is the secure version of HTTP, and it encrypts data between the user's browser and the server.
* RDP - Port 3389, RDP is a proprietary protocol developed by Microsoft, which allows a user to control a remote computer as if they were physically present at that computer.
* Ping - Port ICMP, Ping is not associated with a specific port, as it operates at the ICMP level.