# Why is this topic important?
- Virtual private clouds are very useful tools that all IT professionals would benefit from gaining familiarization.

## How can one host within a VPC, any services that need to be public?
- In order to host any service within a VPC to the public we can simply use NAT (network address translation). NAT will match a private IP address to a public one. The public can access the service while still being inside the VPC.

## What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
- Some examples of public accessible services would be: Web servers, load balancers, public facing applications etc. Some examples of private-accessible would be: database servers, application servers, internal APIs etc.

## What are the trade-offs of using a VPC vs traditional infrastructure?
- Advantages are: Scalability, cost efficiency, flexibility and global reach. Some disadvantages would be: dependency on internet, security concerns, data transfer costs and many more.