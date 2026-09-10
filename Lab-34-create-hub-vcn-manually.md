# create hub vcn manually

A Hub VCN (Virtual Cloud Network) is a central network used to connect multiple VCNs, such as spoke VCNs, through a common networking architecture.

A typical hub-and-spoke architecture looks like this:

                    Internet
                       |
                Internet Gateway
                       |
                  +---------+
                  | Hub VCN |
                  +---------+
                  /         \
                 /           \
        Spoke VCN 1       Spoke VCN 2

The Hub VCN can contain shared networking components such as:

* Internet Gateway
* Dynamic Routing Gateway (DRG)
* Route Tables
* Security Lists
* Subnets

# 2. Prerequisites

Before creating the Hub VCN, make sure you have:

* An OCI account
* Access to the OCI Console
* A compartment where the VCN will be created
* Permission to create networking resources

# 3. Open the OCI Console

1.Log in to the OCI Console.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 12 35 48 PM" src="https://github.com/user-attachments/assets/b054c069-242b-444a-9ff5-07f4949ac558" />

2.Open the navigation menu.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 12 37 15 PM" src="https://github.com/user-attachments/assets/cc25cd8d-7465-4732-a898-4df813a1feeb" />

3.Select:
Networking
   → Virtual Cloud Networks

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 12 38 45 PM" src="https://github.com/user-attachments/assets/fbd1705e-995b-40f4-a711-96e6a84f54f8" />

4.Select the required Compartment.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 12 40 04 PM" src="https://github.com/user-attachments/assets/aab259b7-4c98-4c76-a510-c956c68cffac" />

# 4. Create the Hub VCN

Click:

Create VCN

Enter the following details.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 1 15 58 PM" src="https://github.com/user-attachments/assets/f6674fff-bf10-4963-8de2-9f81c05a12d5" />

Click:

Create VCN

The Hub VCN is now created.

# 5. Hub VCN CIDR

The CIDR block defines the private IP address range available inside the VCN.

Example:

10.0.0.0/16

This range should not overlap with the CIDR blocks of the spoke VCNs.

# 6. Create Hub Subnets

After creating the VCN, create the required subnets.

Go to:

Hub-VCN
   → Subnets
   → Create Subnet

For example, create a public subnet.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 1 24 24 PM" src="https://github.com/user-attachments/assets/8d2932cb-82e4-4907-8859-a98f302f6f20" />

Click:

Create

# 7.Create an Internet Gateway

An Internet Gateway allows resources with public IP addresses to communicate with the Internet.

Go to:

Hub VCN
   → Internet Gateways
   → Create Internet Gateway

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 16 29 PM" src="https://github.com/user-attachments/assets/e3c1fc8f-7bcd-48bb-8556-caddeef26c72" />

Click:

Create Internet Gateway

# 8. Create a Route Table for the Public Subnet
Go to:

Hub VCN
   → Route Tables
   → Create Route Table

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 22 37 PM" src="https://github.com/user-attachments/assets/9cd815b0-4838-4884-b8a3-48e2b8f95a25" />

Add a route rule:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 23 48 PM" src="https://github.com/user-attachments/assets/c37c40a0-82bb-43cf-a5ac-b41f0521ab8c" />

Associate this route table with:

Hub-Public-Subnet

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 28 28 PM" src="https://github.com/user-attachments/assets/b51ca293-a801-4dc4-b471-d46c4af9d232" />

9. Configure Security Lists

Security Lists control traffic entering and leaving VNICs attached to subnets.

Go to:

Hub VCN
   → Security Lists

For SSH access, an ingress rule can be added:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 35 37 PM" src="https://github.com/user-attachments/assets/4e079442-89be-4190-8b42-d94096451dac" />

# 10.Create a Dynamic Routing Gateway

For a hub-and-spoke architecture, the Dynamic Routing Gateway (DRG) can be used as the central routing point between the Hub VCN and other VCNs or networks.

Go to:

Networking
   → Dynamic Routing Gateways

Click:

Create Dynamic Routing Gateway

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 48 12 PM" src="https://github.com/user-attachments/assets/63cd1f7c-de03-4206-928b-1bf63aaf7e22" />

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 49 44 PM" src="https://github.com/user-attachments/assets/c737e42b-c446-4657-b88b-8053057617fe" />

Click:

Create

# 11.Attach the DRG to the Hub VCN

Open:

Hub-DRG
   → Attachments
   → Create Virtual Cloud Network Attachment

Select:

VCN:
Hub-VCN

Click:

Create

The DRG is now attached to the Hub VCN.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 54 14 PM" src="https://github.com/user-attachments/assets/86b9cb7d-f7d1-4f92-b8df-ca8fbcaebe82" />

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 2 57 44 PM" src="https://github.com/user-attachments/assets/b242cac8-3ceb-46f9-b3a3-cef54baae698" />


