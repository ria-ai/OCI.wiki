# Oracle Cloud Compartment
A Compartment in [Oracle Cloud](https://www.oracle.com/cloud) is a logical container used to organize and isolate cloud resources.

Think of it like folders on your computer:

Tenancy = Entire computer
Compartment = Folder
Resources (VMs, databases, storage) = Files inside the folder
Example Structure
```
Tenancy
├── Production
│   ├── Web Server
│   └── Database
├── Development
│   ├── Test VM
│   └── Storage
└── HR
    └── Applications
```
## Why Compartments Are Used
Organization
Separate Production, Development, and Testing environments.
Access Control
Give different teams access to different compartments.
Billing & Tracking
Track resource usage by project or department.
Security
Resources in one compartment can have different permissions from another.

# Creating a Compartment
1.Log in to Oracle Cloud Console.

<img width="1440" height="900" alt="Screenshot 2026-06-04 at 10 41 55 AM" src="https://github.com/user-attachments/assets/fbcf0f7a-4cab-4cb4-8bc6-7a8a0100e2de" />

2.Open Identity & Security → Compartments.

<img width="1440" height="900" alt="Screenshot 2026-06-04 at 10 44 22 AM" src="https://github.com/user-attachments/assets/34518506-c61b-4904-b6b8-0189d0c627fa" />

3.Click Create Compartment.

<img width="1440" height="900" alt="Screenshot 2026-06-04 at 10 46 04 AM" src="https://github.com/user-attachments/assets/1342fe9c-45b1-422e-b247-e6a1daad0d56" />

4.Enter:
Name (e.g., hub_compartment)

Description

Parent Compartment (usually Root/Tenancy)

<img width="1440" height="900" alt="Screenshot 2026-06-04 at 11 27 46 AM" src="https://github.com/user-attachments/assets/dbe660bd-cc2c-411e-8509-5187b8ef8cef" />

5.Click Create.

# Child Compartments
Child Compartments are compartments created inside another compartment instead of directly under the Root.

If we will not create child compartment then the services which we create will automatically create under root compartment. And anyone can access it.

# Structure
You can create compartments inside other compartments up to six levels. This helps you organize resources based on your company structure (like department → project → environment).

# Creation of Child Compartments
# Step 1:
• Log in to OCI.

• Click the Menu/ Burger menu (top-left ☰).

• Click Identity & Security.

• Click Compartments

# Step 2:
Click the blue Create Compartment button.

<img width="1440" height="900" alt="Screenshot 2026-06-05 at 1 32 52 PM" src="https://github.com/user-attachments/assets/e17f4214-02cf-49b1-9d69-d24e7707dae4" />

# Step:3
• Name: Enter a name (e.g., hub_network_compartment)

• Description: Write what it is used for (e.g., For networking services)

• Parent Compartment: This is the most important step. Choose where to create it:
```
  • If you select Root, it will be a main compartment 

  • If you select any existing compartment, it will become a Child Compartment 
```
<img width="1440" height="900" alt="Screenshot 2026-06-05 at 1 37 54 PM" src="https://github.com/user-attachments/assets/0949a581-73c2-41ec-9413-44c79f9e77fb" />

Step:4
Click create compartment.
