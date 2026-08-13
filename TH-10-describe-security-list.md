# OCI Security List

A Security List in Oracle Cloud Infrastructure (OCI) is a set of firewall rules that controls network traffic entering and leaving resources such as compute instances in a subnet.

Think of it as a virtual firewall for a subnet.
# Components of Security List

Source

Destination

Port

Protocol

Main types of rules

1. Ingress Rules — Incoming traffic

Control traffic coming into your subnet/instance.
Example: Allow SSH from your IP:
Source: 203.0.113.10/32
Protocol: TCP
Destination port: 22

2. Egress Rules — Outgoing traffic

Control traffic leaving your subnet.
Example:
Destination: 0.0.0.0/0
Protocol: All
Allows the instance to access the internet.

Example

Suppose you have an OCI Linux VM:
```
Internet
   |
   | TCP 22
   ↓
Security List
   |
   ↓
Linux VM
```
If the Security List has an ingress rule allowing TCP port 22, you can connect to the VM using SSH.

Important points
A Security List is associated with a subnet, not directly with an individual VM.
The rules apply to the VNICs/resources in that subnet.
You can have multiple Security Lists associated with a subnet.
Security Lists are stateful by default, meaning return traffic for an allowed connection is automatically allowed.
Common ports:
22 → SSH
80 → HTTP
443 → HTTPS
3389 → RDP