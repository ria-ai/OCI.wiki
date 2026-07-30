# Encrypt Block Volume with Customer Managed Keys
Encrypting a Block Volume with Customer Managed Keys means protecting the OCI Block Volume using encryption keys created and controlled by the customer through Oracle OCI Vault.

Instead of using Oracle Managed Keys, the customer selects their own Vault encryption key for better control, security, and compliance.

Purpose

• Protect stored block volume data

• Provide customer control over encryption keys

• Improve security and compliance

• Support centralized key management through OCI Vault

Benefits

• Full customer control over encryption

• Better security and compliance

• Key rotation support

• Centralized key management

• Secure storage protection

How It Works
```
OCI Compute Instance
          ↓
Block Volume
          ↓
Encrypted using Customer Managed Key
          ↓
OCI Vault stores the encryption key
```
# Steps to Encrypt Block Volume with Customer Managed Keys
# Step 1:
Open:

Block Volumes

And select an existing Block Volume.
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 5 02 58 PM" src="https://github.com/user-attachments/assets/34ebdcec-91af-4a83-bb79-2aed30933229" />

# Step 2:
Inside block volume

Check for Encryption key and Click on Assign
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 5 06 12 PM" src="https://github.com/user-attachments/assets/02edbc2a-0de0-48c7-b083-f2cd04c82675" />

# Step 3:
Inside Assign master encryption key

Choose vault and master encryption key

Click assign
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 5 08 53 PM" src="https://github.com/user-attachments/assets/db437cb3-4e05-4c3c-82e1-1d353bef5f52" />

Our Key is Assign successfully to Block Volume

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 5 10 01 PM" src="https://github.com/user-attachments/assets/5fb92db3-4f2e-4ecb-9ecc-90d194d185d0" />





