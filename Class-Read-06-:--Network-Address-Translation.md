# Why is this topic Important
- NAT is widely used all around the world for IPv4 so it is important that we understand its usage and how to no exhaust our network.

## What is the main purpose for implementing NAT on a network?
- NAT plays a crucial role in optimizing address usage, enhancing security, and providing flexibility in network design.

## At what layer of the OSI model does NAT happen?
- Network Layer (Layer 3) 

## What happens to packets when NAT runs out of addresses in the pool of available IPs?
- When NAT runs out of available addresses in its pool, it can lead to a situation known as "NAT exhaustion." This occurs when there are more internal devices requiring translation to unique public IP addresses than there are available addresses in the NAT pool. You can have Packet Drops, Connection failures etc

## What disadvantage does using NAT pose for routers?
- Complicates tunneling protocols such as IPsec, Certain applications will not function while NAT is enabled. Translation results in switching path delays. 
