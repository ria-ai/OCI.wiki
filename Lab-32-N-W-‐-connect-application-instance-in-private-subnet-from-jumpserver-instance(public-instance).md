# N/W - connect application instance in private subnet from jumpserver instance(public instance)

# Scenario

An Application Instance is deployed in a private subnet without a public IP address. To securely access this instance, a Jump Server is deployed in a public subnet with a public IP address. The required Security List and Route Table configurations are in place to allow communication between the two instances. The objective is to validate connectivity and establish SSH access from the Jump Server to the Application Instance using its private IP address.

# Prerequisites

1. A VCN must be available.

2. One Public Subnet for the Jump Server.

3. One Private Subnet for the Application Instance.

4. A Jump Server instance deployed in the Public Subnet with:

Public IP Address

Private IP Address

5. An Application Instance deployed in the Private Subnet with:

Private IP Address

# Steps:

# Step 1: Log in to the Jump Server

**Connect to the Jump Server (bastion_server) using its Public IP address and SSH key.**

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 10 42 50 AM" src="https://github.com/user-attachments/assets/93f75650-772d-49ce-ad75-9345af100991" />

# Step 2: Configure Ingress Rules on the Private Subnet

To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:

• Allow ICMP traffic from the Public Subnet CIDR for Ping validation.

• Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.