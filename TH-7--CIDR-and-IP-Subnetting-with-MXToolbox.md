1. What is CIDR?
CIDR (Classless Inter-Domain Routing) is a way of representing an IP address and its network prefix.
CIDR replaced this with a flexible system using a Slash Notation (e.g., /24). This number indicates how many bits are dedicated to the Network portion of the address, leaving the rest for Hosts.

Instead of old class-based IPs (Class A, B, C), CIDR uses:
```
 ``IP Address / Prefix Length``
```
Example:
```
192.168.1.0/24
```
# Meaning:

192.168.1.0 = Network Address
/24 = First 24 bits are the network portion
Remaining 8 bits are for hosts

# Common CIDR values:
```
# CIDR | Subnet Mask | Usable Hosts

/24 | 255.255.255.0 | 254
/25 | 255.255.255.128 | 126
/26 | 255.255.255.192 | 62
/27 | 255.255.255.224 | 30
/28 | 255.255.255.240 | 14
```
# 2. What is IP Subnetting?

Subnetting divides a large network into smaller networks (subnets).
Example:
```
192.168.1.0/24
```
can be split into:
```
192.168.1.0/25
192.168.1.128/25
```
# Benefits:

Better security
Efficient IP usage
Reduced network traffic

3. Using MXToolbox CIDR Calculator

MXToolbox provides an online subnet calculator.

Website:

[MXToolbox CIDR Calculator](https://mxtoolbox.com/subnetcalculator)

Steps:

1.Open the calculator.

<img width="1440" height="900" alt="Screenshot 2026-06-11 at 1 52 49 PM" src="https://github.com/user-attachments/assets/b2f948b5-d694-434e-bba7-47f39cd06cd7" />

2.Enter an IP address (e.g., 192.168.1.0).

<img width="1440" height="900" alt="Screenshot 2026-06-11 at 1 54 29 PM" src="https://github.com/user-attachments/assets/f2a720de-db7f-446b-b7c3-45a1e8d2f6a1" />

3.Enter CIDR notation (e.g., /24).

<img width="1440" height="900" alt="Screenshot 2026-06-11 at 1 56 02 PM" src="https://github.com/user-attachments/assets/337a0342-cc34-409b-98f8-a1f2173195d6" />

4.Click Calculate.

The tool shows:

Network Address
Broadcast Address
Subnet Mask
First Host
Last Host
Number of Hosts

Example:

Input:
```
IP Address: 192.168.1.0
CIDR: /24
```
Output:
```
Network Address : 192.168.1.0
Broadcast Address : 192.168.1.255
Usable Range : 192.168.1.1 - 192.168.1.254
Subnet Mask : 255.255.255.0
Hosts : 254
```



