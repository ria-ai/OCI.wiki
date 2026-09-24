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

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 12 23 25 PM" src="https://github.com/user-attachments/assets/6555f67e-60c9-440a-b205-8a9ab2bd8040" />

# 2. Ping google.com

Once connected to the Application server, attempt to ping google.com.Observe that the ping request fails.

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 12 09 56 PM" src="https://github.com/user-attachments/assets/18b93a4f-a3ef-41c3-a652-5ed8aa93c137" />

# 3. Create a NAT Gateway

* To create a NAT Gateway, follow these steps:

* Navigate to the Networking section.

* Go to VCN and select Spoke VCN.

* Choose NAT Gateways from the options.

* Create a new NAT Gateway

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 39 08 AM" src="https://github.com/user-attachments/assets/0cb3aafa-2332-41a4-8e7f-6eafa14dbfe7" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 40 17 AM" src="https://github.com/user-attachments/assets/1369cf39-d138-4fe8-b9ff-ca9a8232d503" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 12 12 46 PM" src="https://github.com/user-attachments/assets/ce0eeb09-935f-4fa7-bee6-61db295b1b59" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 42 43 AM" src="https://github.com/user-attachments/assets/3d54fe99-8510-4668-9045-ce88b24e9771" />

# 4. Add a Route Rule for NAT Gateway

To add a route rule for the NAT Gateway, follow these steps:

Go to the Private-Subnet in the Spoke VCN.

Select the associated Route Table.

Add a Route Rule for the newly created NAT Gateway to enable one-way internet connectivity from the Private Instance.

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 12 13 28 PM" src="https://github.com/user-attachments/assets/81b93c64-aac2-4a11-a441-c0ce17a69803" />

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 12 13 54 PM" src="https://github.com/user-attachments/assets/3fa3ed1b-ed3a-430e-bbfb-eed3a6b2aafc" />

# 5. Ping to google.com working

Ping google.com from Application server instance again. We can see that the Ping is NOW working

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 12 14 37 PM" src="https://github.com/user-attachments/assets/f7c02404-8791-48ad-9c6c-30b4ed14d483" />

