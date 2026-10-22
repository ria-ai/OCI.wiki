# How to create custom image and create instance with the image

# What is a Custom Image?

A Custom Image is a reusable copy of an existing OCI instance that contains:

* Operating System (OS)

* Installed Software

* Applications

* Configuration Files

* Packages

* System Settings

**In simple terms:**

A Custom Image is a template of a fully configured server that can be used to create new instances with the same configuration.

# Why Do We Create a Custom Image?

If we need to create multiple servers with the same setup, installing and configuring everything manually on each server would take a lot of time.

By creating a Custom Image, we can reuse the existing server configuration and quickly launch new instances.

**Benefits**

* Saves deployment time

* Ensures consistent configuration

* Reduces manual effort

* Minimizes human errors

* Enables faster server provisioning

# What Is a Custom Image Used For?

**1. Application Deployment**

When a server already has all required software and applications installed, a Custom Image can be used to create additional servers with the same setup.

Example:

Server-1
```
├── Apache
├── Java
├── Tomcat
└── Application
```
**Create a Custom Image and launch:**

Server-2

Server-3

Server-4

with the same configuration.

**2. Backup and Recovery**

A Custom Image can serve as a backup of a configured server. If the original server fails or is deleted, a new instance can be launched from the image.

**3. Scaling**

When application demand increases, additional instances can be created quickly from the Custom Image instead of configuring new servers from scratch.

**4. Disaster Recovery**

In the event of server failure, a replacement server can be deployed rapidly using the Custom Image.

# When Do We Use a Custom Image?

**Scenario 1:** Multiple Identical Servers Are Required

When several servers need the same operating system, software, and configuration.

**Scenario 2:** Software Is Already Installed

When the source server already contains:

Java

Apache

Tomcat

Python

Monitoring Tools

Business Applications

and we want the same setup on new servers.

**Scenario 3:** Training and Lab Environments

To quickly create multiple machines with identical configurations for training or testing purposes.

**Scenario 4:** Production Environments

To maintain standardization and consistency across production servers.

# What Gets Copied in a Custom Image?

**Included**

Operating System

Installed Packages

Applications

Configuration Files

Data stored on the Boot Volume

**Not Included**

Public IP Address

Private IP Address

VCN

Subnet

NSGs

Security Lists

Network Configuration associated with the original instance

# Scenario

An existing OCI instance already has the required software installed and configured. The goal is to create a Custom Image from this server and then launch a new application instance using that Custom Image.

# Step 1: Verify required Softwares Installed on the Source Instance
```
yum list installed 
```
<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 15 33 PM" src="https://github.com/user-attachments/assets/4a8b89d5-3cb6-442e-aebe-510b7cb42701" />

Also, verify the list of applications we want in the instance created from the custom image.
```
yum list installed <software/service name>
```

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 28 35 PM" src="https://github.com/user-attachments/assets/1ead6c6c-62b0-4ba7-93fa-b17e7303338d" />


📦 Briefing of Installed Packages

📂 unzip

Overview: unzip is a utility used to extract files from compressed .zip archives.

Use Cases:

Extract application packages Restore backups Manage compressed files

🌐 curl

Overview: curl is a command-line tool used for transferring data to and from servers using multiple protocols.



Use Cases:

API interaction (HTTP/HTTPS) Download/upload files Test service endpoints

🔌 telnet

Overview: Telnet is a network diagnostic utility used to test TCP connectivity between systems.

Use Cases:

Verify if a port is reachable Check service availability Troubleshoot connectivity issues

# Step 2: Create a Custom Image

**Navigate to:**

OCI Console → Compute → Instances → Select the Source Instance

**Click:**

Actions→ More Actions → Create Custom Image

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 34 42 PM" src="https://github.com/user-attachments/assets/c401c86d-3d29-415b-b071-7fc3b462eb2a" />

**Provide:**

Name: amazon_custom_image

Compartment: Select Required Compartment

Click:

Create Custom Image

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 36 52 PM" src="https://github.com/user-attachments/assets/d3e31fba-0e9a-4c1d-9b86-a42cf666e038" />

**Monitor the image creation process:**

Compute

→ Custom Images

**Verify:**

State = Available

Monitor the image creation process:

Compute

→ Custom Images

Verify:

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 43 54 PM" src="https://github.com/user-attachments/assets/a3e4e5da-e086-4627-bcf9-6e5dde78b492" />

# Step 3: Launch a New Instance from the Custom Image

**Navigate to:**

Compute → Instances → Create Instance

**Enter:**

Instance Name: test_instance

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 52 37 PM" src="https://github.com/user-attachments/assets/4d82bd12-42b1-47b4-
9247-fc27b139ddea" />

**Under Image and Shape:**

Change Image

→ My Images

→ Select bastion_hardened_image_12062026

Select the required shape as per requirement.

Under Image and Shape:

Change Image

→ My Images

→ Select amazon_custom_image

Select the required shape as per requirement.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 4 54 46 PM" src="https://github.com/user-attachments/assets/665cfc81-05b8-4007-8a04-9616de422bfb" />

**Fill all the required details**

**And Click Create**

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 00 56 PM" src="https://github.com/user-attachments/assets/3b67863f-87ff-4878-a50c-a8eba130acc9" />

# Step 4: Connect to the New Instance

Connect instance via putty

And verify the security softwares

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 25 01 PM" src="https://github.com/user-attachments/assets/65dbf7fe-0008-404c-8826-428e778668c8" />

**Validation**

* Installed software verified on source server

* Custom Image created successfully

* Custom Image state is Available

* New instance launched from Custom Image

* Public IP assigned

* SSH access successful

* Software and configurations inherited from Custom Image

* Application accessible on the new instance

# Short Answer

A Custom Image in OCI is a reusable template created from an existing configured instance. It contains the operating system, installed software, applications, and configuration settings. Custom Images are used to quickly deploy identical servers, maintain configuration consistency, reduce deployment time, support scaling, and simplify backup and disaster recovery processes.










