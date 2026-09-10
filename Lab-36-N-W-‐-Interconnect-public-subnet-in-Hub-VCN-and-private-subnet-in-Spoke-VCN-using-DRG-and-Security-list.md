# N/W - Interconnect public subnet in Hub VCN and private subnet in Spoke VCN using DRG and Security list

# 1. Objective

In this lab, we will connect a Public Subnet in the Hub VCN to a Private Subnet in the Spoke VCN using:

* Hub VCN
* Spoke VCN
* Dynamic Routing Gateway (DRG)
* Route Tables
* Security Lists

The objective is to allow an instance in the Hub Public Subnet to communicate with an instance in the Spoke Private Subnet.

# 2. Network Architecture
```
                    HUB VCN
                  10.0.0.0/16
                       |
              +----------------+
              | Public Subnet  |
              | 10.0.1.0/24   |
              |                |
              | Hub Instance   |
              +-------+--------+
                      |
                      | Route to Spoke
                      |
                   +--+--+
                   | DRG |
                   +--+--+
                      |
                      | Route to Hub
                      |
              +-------+--------+
              | Private Subnet |
              | 10.1.1.0/24   |
              |                |
              | Spoke Instance |
              +----------------+
                       |
                  SPOKE VCN
                 10.1.0.0/16


# 3. Prerequisites

Before starting, make sure you have:

* Hub VCN already created
* Hub Public Subnet already created
* Spoke VCN already created
* Spoke Private Subnet already created
* DRG already created
* DRG attached to Hub VCN
* DRG attached to Spoke VCN
* Instances created in the Hub Public Subnet and Spoke Private Subnet

# 4. Check DRG Attachments

Go to:
```
OCI Console
   ↓
Networking
   ↓
Dynamic Routing Gateways
   ↓
Hub-DRG
   ↓
DRG Attachments
```
You should see:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 6 59 17 PM" src="https://github.com/user-attachments/assets/522b09d1-e45b-4e14-a763-26cc7ca1ef80" />

Both attachments should be in an available/attached state.

# 5. Configure Hub Route Table

The Hub Public Subnet needs a route that tells OCI:

"Traffic destined for the Spoke VCN should go through the DRG."

Go to:
```
Networking
   ↓
Virtual Cloud Networks
   ↓
Hub-VCN
   ↓
Route Tables
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 7 10 42 PM" src="https://github.com/user-attachments/assets/9722efe4-c30c-44bf-a09c-83692b23d6f5" />

Click:
```
Add Route Rules
```
# 6. Hub Route Table

The Hub Public Route Table should now contain a rule similar to:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 7 14 26 PM" src="https://github.com/user-attachments/assets/a0348f57-2459-4cf5-838b-ce45e3feaa47" />

The second rule is used for Internet access and is separate from the Hub-to-Spoke communication.

# 7. Configure Spoke Route Table

Now configure the route table associated with the Spoke Private Subnet.

Go to:
```
Networking
   ↓
Virtual Cloud Networks
   ↓
Spoke-VCN
   ↓
Route Tables
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 7 22 38 PM" src="https://github.com/user-attachments/assets/7585167c-7cc1-4bfa-9fbf-b9e0abdc975f" />

Click:
```
Add Route Rules
```

# 8. Spoke Route Table

The Spoke Private Route Table should now have:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 7 26 32 PM" src="https://github.com/user-attachments/assets/be267978-45ed-48de-8631-53f33b45bb2b" />

# 9. Configure Security List – Spoke Private Subnet

The Spoke Private Subnet's Security List must allow traffic coming from the Hub Public Subnet.

Go to:
```
Spoke-VCN
   ↓
Security Lists
   ↓
Security List associated with Spoke-Private-Subnet
```
Click:
```
Add Ingress Rules
```
For an SSH connectivity test, configure:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 7 35 27 PM" src="https://github.com/user-attachments/assets/c39a1480-2265-402c-842d-22eea4c97958" />

Click:
```
Add Ingress Rules
```
# 10. Why Use the Hub Subnet CIDR as the Source?

This is an important point.

When the Hub instance communicates with the Spoke instance through the DRG, the source address is normally the Hub instance's private IP address.

# 11. Configure Security List – Hub Public Subnet

The Hub side also needs to allow the required return traffic.

Go to:
```
Hub-VCN
   ↓
Security Lists
   ↓
Security List associated with Hub-Public-Subnet
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 7 50 39 PM" src="https://github.com/user-attachments/assets/0145f415-31fb-42ac-b7f8-67bb54da4d3e" />

# 12. Configure Spoke Security List Egress

The Spoke instance must also be able to send the response back to the Hub.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 8 19 27 PM" src="https://github.com/user-attachments/assets/9b603d35-b246-4be9-b3f6-73c6cbcc6b79" />





