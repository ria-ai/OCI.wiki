# ICMP Protocol

ICMP (Internet Control Message Protocol) is a network protocol used by devices to send error messages, status information, and diagnostic information about IP network communication.

It works at the Network Layer (Layer 3) of the OSI model and is commonly used with IPv4 and IPv6.

Common example: ping
When you run:
```
ping 8.8.8.8
```
ICMP is used:
```
Your Computer
     |
     | ICMP Echo Request
     ↓
  8.8.8.8
     |
     | ICMP Echo Reply
     ↓
Your Computer
```
If you receive an Echo Reply, it indicates that the destination is reachable and responding.

ICMP and ports

A very important point:

ICMP does not use TCP or UDP ports.

For example:

TCP → Port 22 (SSH)

TCP → Port 443 (HTTPS)

UDP → Port 53 (DNS)

ICMP → No port number

Instead, ICMP uses message types and codes.
ICMP in OCI Security Lists

In OCI, you can create a Security List rule to allow ICMP traffic.

For example, to allow ping:
```
Direction: Ingress
Source: 0.0.0.0/0
Protocol: ICMP
ICMP Type: 8 (Echo Request)
```
Then a machine may be able to respond to:
```
ping <OCI-VM-IP>
```
