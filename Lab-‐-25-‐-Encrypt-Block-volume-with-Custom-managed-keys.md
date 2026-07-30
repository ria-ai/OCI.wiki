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

