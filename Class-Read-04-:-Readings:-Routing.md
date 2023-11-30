# Why is this topic important
- In cyber security we use VMs a lot to test things and to host machines for day to day operations so it is important to know how the networks work on these machines.

## Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
- By using a Host-Only Adapter, you can simulate a scenario where the virtual machine is disconnected from the external network, similar to unplugging the Ethernet cable. 

## Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
- If you want to run a server on a virtual machine that should be fully accessible from your physical local area network (LAN), the best network mode in VirtualBox would be "Bridged Adapter."

## What are the three options of promiscuous mode and what does each do?
* Deny - Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM.
* Allow VMs - All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
* Allow All - There are no restrictions in this mode. 

## What is Port Forwarding?
- Port forwarding is a process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address and/or port. 

