# Networking in OCI (Oracle Cloud Infrastructure)

# Definition:
Networking in OCI refers to the set of services and components provided by Oracle Cloud that enable secure communication between resources (like virtual machines, databases, and applications) within the cloud and with external networks such as the internet or on-premises infrastructure.

# What is RFC 1918?

RFC 1918 is a standard defined by the Internet Engineering Task Force in 1996.

It specifies private IPv4 address ranges that are not routable on the public internet, are used inside local networks (LANs) and help conserve public IP addresses.

# What is an IP Address?

An IP (Internet Protocol) address is a unique identifier for a device on a network.
Public IP Address
There are two main types:

1.Public IP

2.Private IP

# Public IP Address

# Definition:

A Public IP is an address that is Globally unique ,Assigned by an ISP (Internet Service Provider) and Used to communicate over the internet. We can check our public ip address by [www.whatismyipaddress.com](https/www.whatismyipaddress.com)
• Accessible from anywhere on the internet

• Must be unique worldwide

• Usually assigned by ISP (e.g., Airtel, Jio)

Example:

• 8.8.8.8 (Google DNS)

• 49.36.x.x (typical ISP IP in India)

# Private IP Address

# Definition:

A Private IP is an address used Inside a local network (LAN) and not accessible directly from the internet Features:

• Not reachable from internet

• Can be reused in many networks

• Used in homes, offices, companies

# Example:

• 192.168.1.1

• 10.0.0.5

• 172.16.0.10

# Work Flow:

1.Your device → Private IP (192.168.1.10)

2.Router → Converts to Public IP (e.g., 49.x.x.x)

3.Internet → Responds

4.Router → Sends back to your device

Every IP network is defined by two mandatory limits (not assignable to any individual system):

Network ID (first address) eg. 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16
Broadcast ID (last address) eg. 10.255.255.255/8, 172.31.255.255/12, and 192.168.255.255/16
CLASS of IP Addresses (IP Addresses are assigned between Network ID and Broadcast ID):

CLASS A: 10.0.0.0/8 to 10.255.255.255/8 (used by large enterprises and corporate networks)
CLASS B: 172.16.0.0/12 to 172.31.255.255/12 (used by medium-sized networks, often in data centers or virtual machines)
CLASS C: 192.168.0.0/16 to 192.168.255.255/16 (default for almost all home routers and small networks)







