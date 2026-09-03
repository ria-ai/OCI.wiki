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

# 6. Create a Route Table for the Public Subnet

A Route Table determines where network traffic should go.

 **Create Route Table**

1.Open the VCN.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 2 18 25 PM" src="https://github.com/user-attachments/assets/f7f82e8e-ea80-43fa-9d16-0d43b5209c16" />

2.Select Route Tables.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 2 19 54 PM" src="https://github.com/user-attachments/assets/fb854c00-cb57-4b9b-8f24-b37c4c8b552e" />

3.Click Create Route Table.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 2 25 56 PM" src="https://github.com/user-attachments/assets/19e31206-8ea3-444b-995f-21e568ec75b9" />

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 2 27 08 PM" src="https://github.com/user-attachments/assets/32dcdf10-c81d-426d-9880-b60736185682" />

# 7. Associate the Route Table with the Public Subnet

Go to:

VCN → Subnets → Public-Subnet

Edit the subnet.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 2 31 46 PM" src="https://github.com/user-attachments/assets/194e6bad-4e68-486f-883e-7779ae68d7f5" />

Click on Save the changes.

# 8. Create Security Lists

A Security List acts as a virtual firewall for the subnet.

Security Lists contain:

* Ingress Rules
* Egress Rules

Ingress

Ingress traffic is incoming traffic.

Example:

Internet → Instance

Egress

Egress traffic is outgoing traffic.

Example:

Instance → Internet

# 9. Configure Security List for the Public Subnet

The Public Instance needs to accept SSH connections.

**Add SSH Ingress Rule**

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 02 02 PM" src="https://github.com/user-attachments/assets/9ae09582-b3b4-403a-bb9d-9991d6937604" />

**ICMP**
<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 04 08 PM" src="https://github.com/user-attachments/assets/0c2e56c2-974a-4e66-ac36-2591453b2def" />


**Add Egress Rule**

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 08 32 PM" src="https://github.com/user-attachments/assets/93b531f5-2833-4491-838f-89924a613164" />

# 10. Configure Security List for the Private Subnet

The Private Instance should accept SSH connections only from the Public Subnet.

**Add SSH Ingress Rule**

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 20 36 PM" src="https://github.com/user-attachments/assets/60e0a447-7d44-4549-bea7-420320f841f1" />

This means:

Only instances from the Public Subnet can connect to the Private Instance using SSH.

**Allow ICMP**

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 25 17 PM" src="https://github.com/user-attachments/assets/3fdecfca-18b7-4483-aa15-06024f998bd3" />

This allows ping requests from the Public Instance.

**Add Egress Rule**

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 30 21 PM" src="https://github.com/user-attachments/assets/cc2b2e2b-db9b-4d3c-a9be-06675dd99e4e" />

# 11. Create the Public Compute Instance

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 51 54 PM" src="https://github.com/user-attachments/assets/29a2a549-3fef-48e0-ae16-a25a3224f5d9" />

This instance will act as a:

Bastion Host / Jump Server.

# 12. Create the Private Compute Instance

Create another Compute Instance.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 3 58 09 PM" src="https://github.com/user-attachments/assets/06a33d18-1f80-4900-98a1-57ebd24e9e3c" />

The Private Instance does not have a Public IP address.

Therefore, you cannot SSH directly from the Internet.

# 13.connect private instance in private subnet from jump server(public_instance)

# Steps

# Step 1:Log in to the Jump Server


Connect to the Jump Server (public_instance) using its Public IP address and SSH key.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 4 14 46 PM" src="https://github.com/user-attachments/assets/c9bf7dcc-ec1f-47b2-9222-a66c2a68ea0c" />

# Step 2: Configure Ingress Rules on the Private Subnet

To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:

• Allow ICMP traffic from the Public Subnet CIDR for Ping validation.

• Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 4 27 10 PM" src="https://github.com/user-attachments/assets/85b3e280-cb5c-4ccc-a37b-78906bc7e2e2" />

# Step 3: Configure Egress Rules on the Public Subnet

To allow outbound communication from the Jump Server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:

• Allow ICMP traffic to the Private Subnet CIDR for Ping connectivity

• Allow TCP Port 22 (SSH) to the Private Subnet CIDR for SSH connectivity.

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 4 34 59 PM" src="https://github.com/user-attachments/assets/4c5737d4-c846-4cd4-b402-6529aba50952" />

# Step 4: Verify Network Connectivity

From the Jump Server, verify connectivity to the Application Instance using the ping command:
```
ping <Application_Instance_Private_IP>
```
```
ping 172.16.1.167
```

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 7 08 19 PM" src="https://github.com/user-attachments/assets/3256d0a2-20b5-4bbf-9861-778604750978" />


our ping is successful, verify SSH port reachability using telnet:
```
telnet <Application_Instance_Private_IP> 22
```
```
telnet 172.16.1.167 22
```

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 7 19 19 PM" src="https://github.com/user-attachments/assets/6c8a1f86-0b01-43b0-b6d1-f614549fe85e" />

Successful responses confirm that network communication and SSH port access between the Jump Server and the Application Instance are working correctly.

# Step 5: Create a Directory and Store the SSH Private Key

Create a directory on the Jump Server to store the SSH private key securely.
```
mkdir keys
```

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 7 30 02 PM" src="https://github.com/user-attachments/assets/047d15f0-30dc-44e1-8d1f-e98b29fb2b39" />

Navigate to the directory and create a file with the .pem extension. Paste the private key content into the file and save it.
```
cd keys
```
```
vi privatekey.pem
```

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 7 48 35 PM" src="https://github.com/user-attachments/assets/f39904ac-f980-4d75-8d45-dd4755f5ff95" />

Assign the appropriate permissions to the private key file to ensure secure SSH authentication.
```
chmod 600 <path of file>
```
```
chmod 600 ~/keys/privatekey.pem
```

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 7 55 46 PM" src="https://github.com/user-attachments/assets/af8ada95-759b-4992-86d8-b889399f8a1a" />

# Step 6: Log in to the Application Instance from the Jump Server

Use the SSH private key stored on the Jump Server to establish an SSH connection to the Application Instance using its private IP address.
```
ssh -i <path of ssh key file> opc@<Application_Instance_Private_IP>
```
```
ssh -i ~/keys/privatekey.pem opc@172.16.1.167
```

<img width="1440" height="900" alt="Screenshot 2026-09-03 at 8 01 04 PM" src="https://github.com/user-attachments/assets/6e9a728e-3100-4ebf-8d8d-a881a6c727cc" />

Our connection is successful; we are successfully login in to the Application Instance.


























































