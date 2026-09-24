# N/w - NAT GW - connect Private instance with one way connectivity to internet

**Objective:**

Establish one-way internet connectivity from the private instance.

(A) Log in to a private instance in the Spoke Virtual Cloud Network (VCN) using the Bastion server.

(B) Configure the NAT Gateway to enable instances in the private subnet to access the internet while blocking any inbound internet traffic.

# 1. Access the Application server

Connect to the Application server via the Bastion Server.
```
ssh -i /home/opc/keys/privkey.pem opc@192.168.0.142
```

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 32 36 AM" src="https://github.com/user-attachments/assets/10db5d3b-023a-4310-975f-6c3dbf6533c2" />

# 2. Ping google.com

Once connected to the Application server, attempt to ping google.com.Observe that the ping request is successful.

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 27 50 AM" src="https://github.com/user-attachments/assets/39c311c9-6725-4066-8c4d-595fd7f37d30" />

# 3. Create a NAT Gateway

* To create a NAT Gateway, follow these steps:

* Navigate to the Networking section.

* Go to VCN and select Spoke VCN.

* Choose NAT Gateways from the options.

* Create a new NAT Gateway

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 39 08 AM" src="https://github.com/user-attachments/assets/0cb3aafa-2332-41a4-8e7f-6eafa14dbfe7" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 40 17 AM" src="https://github.com/user-attachments/assets/1369cf39-d138-4fe8-b9ff-ca9a8232d503" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 41 47 AM" src="https://github.com/user-attachments/assets/f2d65afc-b1b0-4135-a375-761e49b6fd0b" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 42 43 AM" src="https://github.com/user-attachments/assets/3d54fe99-8510-4668-9045-ce88b24e9771" />

# 4. Add a Route Rule for NAT Gateway

To add a route rule for the NAT Gateway, follow these steps:

Go to the Private-Subnet in the Spoke VCN.

Select the associated Route Table.

Add a Route Rule for the newly created NAT Gateway to enable one-way internet connectivity from the Private Instance.

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 46 27 AM" src="https://github.com/user-attachments/assets/3921916b-7546-4ac4-903e-e43b09e0e1a9" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 49 09 AM" src="https://github.com/user-attachments/assets/842b047d-ebaa-43ae-bb6d-b06050b15ff7" />

# 5. Ping to google.com working

Ping google.com from Application server instance again. We can see that the Ping is NOW working

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 52 08 AM" src="https://github.com/user-attachments/assets/dd1a4597-54e6-4f17-9842-582487739530" />

