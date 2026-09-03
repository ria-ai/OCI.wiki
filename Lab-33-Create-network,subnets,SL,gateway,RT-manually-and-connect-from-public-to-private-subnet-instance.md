# Create network,subnets,SL,gateway,RT manually and connect from public to private subnet instance

# OCI Networking: Creating Public and Private Subnets and Connecting Instances


# Overview

In Oracle Cloud Infrastructure (OCI), a Virtual Cloud Network (VCN) provides a private virtual network where cloud resources can communicate securely.

This guide explains how to manually configure:

* Virtual Cloud Network (VCN)
* Public Subnet
* Private Subnet
* Security List (SL)
* Internet Gateway (IG)
* Route Table (RT)
* Compute Instances
* SSH connectivity from a Public Subnet instance to a Private Subnet instance

# 1. Network Architecture

The following architecture will be created:

Internet
|
|
Internet Gateway
|
|
Public Subnet
|
|--- Public Instance (Bastion/Jump Host)
|
|
Private Subnet
|
|--- Private Instance

The Public Instance acts as a Bastion Host (Jump Server).

You can connect:

Your Computer
|
| SSH
v
Public Instance
|
| SSH using Private IP
v
Private Instance

# 2. Create a Virtual Cloud Network (VCN)

# Step 1: Open Networking

1.Log in to the OCI Console.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 16 11 AM" src="https://github.com/user-attachments/assets/438102aa-5406-444d-b692-57e61ad9496c" />

2.Open the Navigation Menu.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 17 39 AM" src="https://github.com/user-attachments/assets/25d177e3-cc49-47e5-900d-03ff81e27ae1" />

3.Select Networking.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 19 18 AM" src="https://github.com/user-attachments/assets/f5926d37-3fca-46c4-9731-cb11e1a67de9" />

4.Click Virtual Cloud Networks.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 20 36 AM" src="https://github.com/user-attachments/assets/d7bf92bf-c4e9-456c-b1d1-9f6909476a25" />

5.Select your Compartment.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 22 33 AM" src="https://github.com/user-attachments/assets/5e0a9e5e-c6ff-45f5-87c8-7b82bf4ae010" />

6.Create VCN.
For manual configuration, select Create VCN.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 44 33 AM" src="https://github.com/user-attachments/assets/5376f171-24e5-4463-9af0-563201f73b00" />

7.So,this is the VCN we have created.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 11 46 08 AM" src="https://github.com/user-attachments/assets/8f32a8ee-c76d-4209-ba6b-11d368585efc" />


# 3. Create a public subnet

A Public Subnet contains instances that can communicate with the Internet through an Internet Gateway.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 08 05 PM" src="https://github.com/user-attachments/assets/6ec16de8-6fc8-48ea-94fa-646fc3c3f904" />

Click Create Subnet.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 18 28 PM" src="https://github.com/user-attachments/assets/13971d5b-9ae2-42d7-bccf-f7037e9c63da" />

# 4. Create a Private Subnet

A Private Subnet contains instances that should not be directly accessible from the Internet.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 22 19 PM" src="https://github.com/user-attachments/assets/d96fea95-f880-4d23-aa1a-d99210b776fa" />

Click Create Subnet.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 25 22 PM" src="https://github.com/user-attachments/assets/5ffe5105-7069-4f36-b04f-9f47aa4bda08" />

# 5. Create an Internet Gateway

An Internet Gateway allows resources in a Public Subnet to communicate with the Internet.

# Steps


1.Open your VCN.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 28 36 PM" src="https://github.com/user-attachments/assets/f87e0d4d-d176-4fd7-bb81-7416a2a69b3b" />


2.Click Internet Gateways.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 30 17 PM" src="https://github.com/user-attachments/assets/8462371e-f758-4804-8d8f-5d32a556a78b" />

3.Click Create Internet Gateway.

4.Enter the name:

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 34 17 PM" src="https://github.com/user-attachments/assets/bf3fe02a-af10-4559-a02f-c963f5cd0052" />

5.Enable the Internet Gateway.

6.Click Create.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 12 38 27 PM" src="https://github.com/user-attachments/assets/78e77ccc-32dc-4dbb-be36-2c4b548ee3a0" />

















