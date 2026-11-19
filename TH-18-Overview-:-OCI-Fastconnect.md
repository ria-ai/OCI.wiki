# Overview : OCI Fastconnect

OCI FastConnect is a dedicated, private network connectivity service that allows organizations to connect their on-premises data centers, corporate offices, or private networks directly to Oracle Cloud Infrastructure (OCI) without using the public internet.

It provides a more reliable, consistent, and secure connection between your company's network and OCI.

<img width="2119" height="602" alt="saved-image-file_000000007c9481f496b906723bd19317" src="https://github.com/user-attachments/assets/eb5036aa-a0b5-4dfc-ad8a-ae25313f3408" />

# 1. What is OCI FastConnect?

Suppose a company has:
- An on-premises data center.
- Applications running in OCI.
- A requirement to transfer data securely between them.
Instead of connecting through the public internet using a VPN, the company can use OCI FastConnect to establish a private network connection.

Example:

A company has an application server in its office and a database server in an OCI VCN. FastConnect allows both environments to communicate through a private connection.

# 2. OCI FastConnect architecture

<img width="1451" height="860" alt="saved-image-file_000000006ca081f4905b76976e4c070e" src="https://github.com/user-attachments/assets/9e0dd5f4-e584-4736-92a6-c977601318f8" />

Main components:
1. On-premises network: Your company's local data center or office network.
2. Customer Premises Equipment (CPE): Your organization's edge router.
3. FastConnect: Dedicated or provider-based private connectivity to Oracle.
4. Virtual Circuit: Logical connection established over FastConnect.
5. DRG (Dynamic Routing Gateway): Connects your network to OCI VCNs.
6. VCN (Virtual Cloud Network): Your private network in OCI.

# 3. Types of FastConnect connectivity

OCI provides three main connectivity models:

1. Colocation with Oracle

Your network equipment is located in an Oracle FastConnect facility. You establish a direct physical connection to Oracle.

2. Oracle Partner

You connect through an Oracle-approved network provider that already has connectivity to Oracle.

3. Third-party provider

You use another network provider to establish connectivity to Oracle.

# 4. What is BGP in FastConnect?

BGP (Border Gateway Protocol) is a routing protocol used to exchange network routes between your on-premises router and Oracle's network.

For example:
- On-premises network: 192.168.1.0/24
- OCI VCN: 10.0.0.0/16
BGP exchanges routing information so both networks know how to reach each other.

FastConnect uses BGPv4 for route exchange.


