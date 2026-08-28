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

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 9 48 01 PM" src="https://github.com/user-attachments/assets/4913de23-8681-44d5-94ba-d61c2d5b4f2e" />

# Step 2: Configure Ingress Rules on the Private Subnet

To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:

• Allow ICMP traffic from the Public Subnet CIDR for Ping validation.

• Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 9 05 58 PM" src="https://github.com/user-attachments/assets/dbbee4ac-1e5c-43e8-a444-67c78c13cd63" />

# Step 3: Configure Egress Rules on the Public Subnet

To allow outbound communication from the Jump Server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:

• Allow ICMP traffic to the Private Subnet CIDR for Ping connectivity

• Allow TCP Port 22 (SSH) to the Private Subnet CIDR for SSH connectivity.

<img width="1440" height="900" alt="Screenshot 2026-08-28 at 7 51 10 PM" src="https://github.com/user-attachments/assets/a80b7544-6d84-433e-bad9-a86dae975c3a" />


# Step 4: Verify Network Connectivity

From the Jump Server, verify connectivity to the Application Instance using the ping command:
```
ping <Application_Instance_Private_IP>
```
```
ping 10.0.1.92
```

<img width="1440" height="900" alt="Screenshot 2026-08-28 at 7 57 33 PM" src="https://github.com/user-attachments/assets/edf6405b-ad67-4bb0-ae9a-309cacd083ab" />

our ping is successful, verify SSH port reachability using telnet:
```
telnet <Application_Instance_Private_IP> 22
```
```
telnet 10.0.1.92 22
```

<img width="1440" height="900" alt="Screenshot 2026-08-28 at 8 04 12 PM" src="https://github.com/user-attachments/assets/fe7fd4a4-a404-4324-b025-6ca6005697d1" />

Successful responses confirm that network communication and SSH port access between the Jump Server and the Application Instance are working correctly.

# Step 5: Create a Directory and Store the SSH Private Key

Create a directory on the Jump Server to store the SSH private key securely.
```
mkdir keys
```

<img width="1440" height="900" alt="Screenshot 2026-08-28 at 8 11 36 PM" src="https://github.com/user-attachments/assets/9c467e85-e62a-4eed-9231-49e5ec37b4cf" />


Navigate to the directory and create a file with the .pem extension. Paste the private key content into the file and save it.
```
cd keys
```
```
vi privatekey.pem
```


<img width="1440" height="900" alt="Screenshot 2026-08-28 at 8 19 18 PM" src="https://github.com/user-attachments/assets/e9206807-8175-45d1-8cf9-558a5c12764a" />

Assign the appropriate permissions to the private key file to ensure secure SSH authentication.
```
chmod 600 <path of file>
```
```
chmod 600 chmod 600 ~/keys/privatekey.pem
```
<img width="1440" height="900" alt="Screenshot 2026-08-28 at 8 27 50 PM" src="https://github.com/user-attachments/assets/fc7b3c4a-783f-4aac-b347-89c4554ffc6a" />

# Step 6: Log in to the Application Instance from the Jump Server

Use the SSH private key stored on the Jump Server to establish an SSH connection to the Application Instance using its private IP address.
```
ssh -i <path of ssh key file> opc@<Application_Instance_Private_IP>
```
```
ssh -i ~/keys/privatekey.pem opc@10.0.1.92
```

<img width="1440" height="900" alt="Screenshot 2026-08-28 at 8 34 46 PM" src="https://github.com/user-attachments/assets/4e0cd3c7-e881-4d6b-aa16-28f468a9146b" />

Our connection is successful; we are successfully login in to the Application Instance.