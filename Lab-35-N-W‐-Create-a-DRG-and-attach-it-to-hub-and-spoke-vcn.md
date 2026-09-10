# N/W- Create a DRG and attach it to hub and spoke vcn

# 1. Objective

In this lab, we will create a Dynamic Routing Gateway (DRG) and attach it to both the Hub VCN and Spoke VCN in Oracle Cloud Infrastructure (OCI).

The DRG acts as a central networking component that allows the Hub VCN and Spoke VCN to communicate.

# Architecture

                    Internet
                       |
                 Internet Gateway
                       |
                +-------------+
                |   HUB VCN   |
                | 10.0.0.0/16 |
                +-------------+
                       |
                       |
                    +-----+
                    | DRG |
                    +-----+
                       |
             +---------+---------+
             |                   |
       +-----------+       +-----------+
       | Spoke VCN |       |   Other   |
       |10.1.0.0/16|       | Networks  |
       +-----------+       +-----------+


# 2. Prerequisites

Before starting, make sure you have:

* OCI Console access
* A Hub VCN already created
* A Spoke VCN already created
* Access to the appropriate compartment
* Permission to create DRGs and VCN attachments

# 3. Create a Dynamic Routing Gateway

Log in to the OCI Console.

Navigate to:
```
Navigation Menu
      ↓
Networking
      ↓
Dynamic Routing Gateways
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 3 27 46 PM" src="https://github.com/user-attachments/assets/d8e32c09-3a91-4f18-af2a-5ade2b820abf" />

Select the appropriate Compartment.

Click:
```
Create Dynamic Routing Gateway
```

# 4. Enter DRG Details

Enter:
```
Name:
Hub-DRG
```
Select the appropriate compartment.

You can leave the other settings at their default values for this basic lab.

Click:
```
Create Dynamic Routing Gateway
```
The DRG will initially show a lifecycle state such as:
```
Provisioning
```
Wait until it becomes:
```
Available
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 3 39 28 PM" src="https://github.com/user-attachments/assets/f6504c31-a756-4a49-b88b-26af9f459705" />

# 5. Attach DRG to Hub VCN

Open the newly created:
```
Hub-DRG
```
Go to:
```
Attachments
```
Click:
```
 Attachment
```

# 6. Select Hub VCN

In the attachment screen, select:
```
Attachment Type:
Virtual Cloud Network
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 3 49 06 PM" src="https://github.com/user-attachments/assets/f2653a33-75dc-4db1-bad9-9a72393a7b3f" />

Select:
```
VCN:
Hub-VCN
```
<img width="1440" height="900" alt="Screenshot 2026-09-10 at 3 55 19 PM" src="https://github.com/user-attachments/assets/0e91aa8e-bae6-4db4-8764-c34cab12b080" />

Click:
```
Create DRG Attachment
```
Wait until the attachment becomes:
```
Attached
```
or the corresponding available/attached state shown by OCI.

# 7. Verify Hub VCN Attachment

Open:
```
Hub-DRG
   ↓
 Attachments
```
You should see something similar to:

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 4 03 37 PM" src="https://github.com/user-attachments/assets/e982bce0-72a2-4d0d-a01f-6ffb72d77866" />

The architecture is now:
```
       +-------------+
       |   HUB VCN   |
       | 10.0.0.0/16 |
       +-------------+
              |
              |
           +-----+
           | DRG |
           +-----+
```

# 8. Attach DRG to Spoke VCN

Now create another DRG attachment.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 4 13 13 PM" src="https://github.com/user-attachments/assets/cbc805c8-14cb-4fb4-a6d5-c5bada241695" />

Click:
```
Create DRG Attachment
```
Wait until the attachment becomes available/attached.

# 9. Verify Both Attachments

Go to:
```
Hub-DRG
   ↓
Attachments
```

You should now have two attachments.

<img width="1440" height="900" alt="Screenshot 2026-09-10 at 4 18 29 PM" src="https://github.com/user-attachments/assets/d42e0cf2-d93e-484e-8ae9-08ff074105c6" />


# 10. Final Architecture
```
                    +----------------+
                    |    HUB VCN     |
                    |  10.0.0.0/16  |
                    +-------+--------+
                            |
                            |
                    +-------+-------+
                    |      DRG      |
                    |    Hub-DRG    |
                    +-------+-------+
                            |
                            |
                    +-------+--------+
                    |   SPOKE VCN    |
                    |198.168.0.0/16                |
                    +----------------+
```





