# Access the instance in private subnet of spoke VCN through bastion server in Public subnet of Hub VCN

# Steps

# Step 1:Log in to the Jump Server

Connect to the Jump Server (bastion_server) using its Public IP address and SSH key.

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 57 40 AM" src="https://github.com/user-attachments/assets/1c409b0d-f45c-446f-bf6f-fb7fcf34209a" />

# Step 2: Configure Ingress Rules on the Private Subnet

To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:

• Allow ICMP traffic from the Public Subnet CIDR for Ping validation.

• Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 01 29 AM" src="https://github.com/user-attachments/assets/aafd4f09-9953-4673-9a97-d4fe56aeae21" />

# Step 3: Configure Egress Rules on the Public Subnet

To allow outbound communication from the Jump Server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:

• Allow all protocols

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 03 58 AM" src="https://github.com/user-attachments/assets/6f48b05b-9e3c-49e5-90a8-aac347d19372" />

# Step 4: Verify Network Connectivity

From the Jump Server, verify connectivity to the Application Instance using the ping command:
```
ping <Application_Instance_Private_IP>
```
```
ping 192.168.0.142
```
<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 09 08 AM" src="https://github.com/user-attachments/assets/09e5275d-3422-4162-bc40-b0bedff8e42b" />


our ping is successful, verify SSH port reachability using telnet:
```
telnet <Application_Instance_Private_IP> 22
```
```
telnet 192.168.0.142 22
```
<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 12 24 AM" src="https://github.com/user-attachments/assets/18288e28-8c62-4693-a5e0-4e0ace531252" />

Successful responses confirm that network communication and SSH port access between the Jump Server and the Application Instance are working correctly.

# Step 5: Create a Directory and Store the SSH Private Key

Create a directory on the Jump Server to store the SSH private key securely.

```
mkdir keys
```
<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 17 04 AM" src="https://github.com/user-attachments/assets/cdcf17aa-6443-40ab-a867-5010d7268bc7" />

Navigate to the directory and create a file with the .pem extension. Paste the private key content into the file and save it.
```
cd keys
```
```
vi privatekey.pem
```
<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 21 04 AM" src="https://github.com/user-attachments/assets/3f9d6ce7-5264-4427-8c80-c2ede06d4ac8" />

Assign the appropriate permissions to the private key file to ensure secure SSH authentication.

```
chmod 600 <path of file>
```
```
chmod 600 ~/keys/privatekey.pem
```
<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 36 15 AM" src="https://github.com/user-attachments/assets/a1d6e29d-198a-4b0b-a37d-4052f607b0d8" />

# Step 6: Log in to the Application Instance from the Jump Server

Use the SSH private key stored on the Jump Server to establish an SSH connection to the Application Instance using its private IP address.
```
ssh -i <path of ssh key file> opc@<Application_Instance_Private_IP>
```
```
ssh -i ~/keys/privatekey.pem opc@192.168.0.142

```

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 11 41 05 AM" src="https://github.com/user-attachments/assets/40665272-3c70-434e-b3d5-735ab7d03731" />

Our connection is successful; we are successfully login in to the Application Instance.








