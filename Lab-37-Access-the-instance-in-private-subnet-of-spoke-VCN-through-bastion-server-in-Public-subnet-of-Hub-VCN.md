# Access the instance in private subnet of spoke VCN through bastion server in Public subnet of Hub VCN

# Steps

# Step 1:Log in to the Jump Server

Connect to the Jump Server (Hub_public_server)using its Public IP address and SSH key.

<img width="1440" height="900" alt="Screenshot 2026-09-11 at 10 15 29 AM" src="https://github.com/user-attachments/assets/61903cb1-628c-4995-b443-96eb8d1b90a1" />

# Step 2: Configure Ingress Rules on the Private Subnet

To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:

• Allow ICMP traffic from the Public Subnet CIDR for Ping validation.

• Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.

<img width="1440" height="900" alt="Screenshot 2026-09-11 at 10 18 57 AM" src="https://github.com/user-attachments/assets/9b7fe8c1-6e02-4767-aae9-00ece699ee2e" />

# Step 3: Configure Egress Rules on the Public Subnet

To allow outbound communication from the Jump Server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:

• Allow all protocols

<img width="1440" height="900" alt="Screenshot 2026-09-11 at 10 22 56 AM" src="https://github.com/user-attachments/assets/f8fa26f3-d4a8-40b4-bae4-a6df0ecc0215" />

# Step 4: Verify Network Connectivity

From the Jump Server, verify connectivity to the Application Instance using the ping command:
```
ping <Application_Instance_Private_IP>
```
```
ping 192.168.100.196
```




