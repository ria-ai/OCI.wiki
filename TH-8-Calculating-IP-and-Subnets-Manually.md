# Step 1: Understand CIDR

CIDR /24 means:

24 bits = Network
8 bits = Host

Example:
```
192.168.1.0/24
```
Subnet Mask:
```
255.255.255.0
```
# Step 2: Find Number of Hosts

Formula:

Example for /24:

Hosts = 

2^8−2=254

(The 2 addresses removed are the Network and Broadcast addresses.)

# Step 3: Find Block Size

Formula:

```Block Size = 256 - Last Octet of Subnet Mask
```
Example:
```
Subnet Mask = 255.255.255.192
```
Block Size:
```
256 - 192 = 64
```
Subnets start at:
```
0, 64, 128, 192
```
# Example: 192.168.1.0/26
Subnet Mask:
```
255.255.255.192
```
Hosts:
```
2^(32-26)-2
= 2^6-2
= 62
```