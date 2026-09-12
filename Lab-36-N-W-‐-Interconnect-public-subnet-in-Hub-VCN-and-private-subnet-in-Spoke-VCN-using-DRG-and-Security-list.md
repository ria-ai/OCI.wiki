# N/W - Interconnect public subnet in Hub VCN and private subnet in Spoke VCN using DRG and Security list

# Objective
To establish network connectivity between:

* A public subnet in the Hub VCN
* A private subnet in the Spoke VCN

using:

* Dynamic Routing Gateway (DRG)
* DRG Attachments
* Route Tables
* Security Lists

# 1. Prerequisites

Before starting, make sure the following resources are available:

**Hub VCN**
* Hub VCN: 10.0.0.0/16
* Public subnet: 10.0.1.0/24
* Internet Gateway
* Route Table
* Security List
* Public instance / Jump Server

**Spoke VCN**
* Spoke VCN: 192.168.0.0/16
* Private subnet: 192.168.1.0/24
* Route Table
* Security List
* Private instance

**DRG**

Create one DRG and attach:

DRG
 ├── Hub VCN Attachment
 └── Spoke VCN Attachment

# 2. Verify Hub VCN

Go to:

OCI Console → Networking → Virtual Cloud Networks

Select the Hub VCN.

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 09 35 AM" src="https://github.com/user-attachments/assets/1c4cb9cf-c086-4c6d-88bd-5e29b5cd86fe" />

# 3. Verify Spoke VCN

Select the Spoke VCN.

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 12 05 AM" src="https://github.com/user-attachments/assets/8b900799-ee83-4954-8d87-4fce68194da1" />

# 4. Create Dynamic Routing Gateway

Navigate to:

OCI Console → Networking → Dynamic Routing Gateways

Click:

Create Dynamic Routing Gateway

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 14 31 AM" src="https://github.com/user-attachments/assets/e446ce17-50cd-4e06-9d52-c05d605cc9b2" />

# 5. Attach DRG to Hub VCN

Open the newly created DRG.

Go to:

Resources → Virtual Cloud Network Attachments

Click:

Create Virtual Cloud Network Attachment

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 19 08 AM" src="https://github.com/user-attachments/assets/c38d105b-bcc6-46ad-aa8c-b282e3cd3124" />

# 6. Attach DRG to Spoke VCN

Again go to:

DRG → Virtual Cloud Network Attachments

Click:

Create Virtual Cloud Network Attachment

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 21 05 AM" src="https://github.com/user-attachments/assets/e3695a10-c9d5-4861-b340-13e6a21ce13a" />

The final DRG attachment structure should be:

             DRG
            /   \
           /     \
          /       \
       Hub        Spoke
       VCN         VCN
  10.0.0.0/16  192.168.0.0/16

# 7. Configure Hub Route Table

The Hub public subnet needs a route to the Spoke VCN.

Go to:

Hub VCN → Route Tables

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 24 27 AM" src="https://github.com/user-attachments/assets/a5c1cf46-f9ff-45df-ac59-e180889a0500" />

# 8. Configure Spoke Route Table

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 26 44 AM" src="https://github.com/user-attachments/assets/64f0ce20-4831-4994-baa1-6d4d2e74e6f5" />


# 9. Configure Hub Security List

The Hub public subnet Security List must allow traffic to the Spoke private subnet.

Go to:

Hub VCN → Security Lists

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 29 47 AM" src="https://github.com/user-attachments/assets/3fe5869e-08b7-4cb5-855c-3ed4415188d6" />

# 10. Configure Spoke Security List

The Spoke private subnet must allow inbound traffic from the Hub network.

Go to:

Spoke VCN → Security Lists

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 31 35 AM" src="https://github.com/user-attachments/assets/2b38ffd2-1570-4143-ba80-d32b78fb361c" />

# 11. Verify the Spoke Private Instance

Connect to the Hub public instance.

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 39 24 AM" src="https://github.com/user-attachments/assets/bb31f6a1-ff49-4e5b-b6ee-f8387b0d75e0" />

From the Hub instance, identify the private IP address of the Spoke instance.

Example:

Spoke Private IP: 192.168.0.142

# 12. Test ICMP Connectivity

From the Hub instance:

ping 192.168.0.142

<img width="1440" height="900" alt="Screenshot 2026-09-12 at 10 44 48 AM" src="https://github.com/user-attachments/assets/6e119a3e-21f9-487a-9e9b-71502cbfd2f1" />

This confirms:

Hub → DRG → Spoke

connectivity.



