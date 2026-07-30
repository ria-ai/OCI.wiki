# Encrypt Boot volume with Custom managed keys
A Boot Volume in Oracle OCI is the primary storage disk attached to a Compute Instance.

It contains:

• Operating System

• System files

• Installed applications

• Boot data

To improve security, OCI allows Boot Volumes to be encrypted using encryption keys stored in OCI Vault.

When Vault-based encryption is used:

• OCI stores the encryption key securely inside OCI Vault

• The Boot Volume data is encrypted at rest • OCI securely retrieves the key whenever the Compute Instance starts

This helps protect sensitive system data from unauthorized access.

Why Encrypt Boot Volume using OCI Vault?

• Improve data security

• Protect operating system files

• Centralized encryption key management

• Better access control using IAM policies

• Support key rotation and auditing

• Meet enterprise security requirements

How It Works
```
Compute Instance
        ↓
Boot Volume
        ↓
Encrypted using Vault Key
        ↓
OCI Vault securely stores the key
```
Whenever the instance boots:

• OCI accesses the encryption key from Vault

• Boot Volume is decrypted securely

• Instance starts normally

# Steps to Encrypt Boot Volume using OCI Vault Key
# Step 1:
Open the required Compute Instance

And Go to:

Storage

And select Boot Volume
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 20 13 PM" src="https://github.com/user-attachments/assets/52aa7cea-64d9-4720-8576-595aaf60cd2d" />

# Step 2:
Inside boot volume

Check Encryption Key and click on Assign

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 22 05 PM" src="https://github.com/user-attachments/assets/e0136704-084f-42ec-a970-24cf48f5ed98" />

# Step 3:
Assign Master Encryption Key:

Select Vault

And Master Encryption Key
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 28 12 PM" src="https://github.com/user-attachments/assets/2f1fa702-48c1-4173-a135-a3b66b52630f" />
Here we get policy error. We need to assign policy for this service.

# Step 4:
Assign policy:

Go to identity & security → policies

Select compartment

Click on create policy
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 31 19 PM" src="https://github.com/user-attachments/assets/fc2f0eba-3069-4ef9-a8e0-f11337a71028" />
Then give:

Name

Description

Choose compartment

Write policy
```
allow service blockstorage to use keys in compartment Hub_compute_and_storage_compartment
```
and click create

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 37 01 PM" src="https://github.com/user-attachments/assets/739b5084-92fb-43b3-a661-4df09e7025d9" />

# Step 5:
After Assigning policy we will be able to assign encryption key to boot volume.

Again Assign Master Encryption Key:

Select Vault And Master Encryption Key

Click Assign
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 41 01 PM" src="https://github.com/user-attachments/assets/1648fc10-dba1-48e9-88cc-fc9222c47ee6" />
Our Key is Assign successfully to Boot Volume
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 4 42 39 PM" src="https://github.com/user-attachments/assets/9e224693-8e61-4ffa-a1c4-14b9cd180277" />



