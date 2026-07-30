# Encrypt Object Storage with Customer Managed Keys
Encrypting Object Storage with Customer Managed Keys means protecting files and objects stored in Oracle OCI Object Storage using encryption keys created and controlled by the customer through OCI Vault.

Instead of using Oracle Managed Keys, the customer selects their own Vault encryption key to secure the stored objects.

Purpose

• Protect stored files and objects

• Provide customer control over encryption keys

• Improve security and compliance

• Centralize encryption management using OCI Vault

Benefits
• Full customer control over encryption

• Better security and compliance

• Secure object protection

• Centralized key management

• Supports key rotation

How It Works
```
User Uploads File
          ↓
OCI Object Storage
          ↓
File Encrypted using Customer Managed Key
          ↓
OCI Vault stores the encryption key
```
Whenever the object is accessed, OCI securely retrieves the key from Vault to decrypt the data.

# Steps to Encrypt Object Storage with Customer Managed Keys
# Step 1:
Open:

Storage → Object Storage → Buckets
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 19 57 PM" src="https://github.com/user-attachments/assets/9f999df0-289d-4fe1-9340-6ef88ac4bc36" />

# Step 2:
Create a new bucket or open an existing bucket.
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 22 21 PM" src="https://github.com/user-attachments/assets/6b2b6904-9804-495d-bf09-de4d73dec2b6" />

# Step 3:
Check for Encryption key and Click on Assign
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 24 14 PM" src="https://github.com/user-attachments/assets/d0c5302a-da6d-4f04-879d-9dd78d8ecee5" />

# Step 4:
Inside Assign master encryption key

Choose:

• Vault

• Encryption Key

But here we get policy error
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 27 25 PM" src="https://github.com/user-attachments/assets/74ff7a14-e2fc-4254-b772-aca5d0938641" />

# Step 5:
Assign policy

Create new policy or click on the existing policy. Here we have policy for vault service. So wee add policy statement only.

Click on policy and Go to Statements

Click on Edit Policy Statements
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 32 43 PM" src="https://github.com/user-attachments/assets/1f9c36a8-b775-4924-85bb-63ce3f50bd93" />
Inside Edit Policy Statements

Click on Additional Rule and add Statement
```
Allow service objectstorage-eu-frankfurt-1 to use keys in compartment Hub_compute_and_storage_compartment
```
And click save changes
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 35 59 PM" src="https://github.com/user-attachments/assets/54709702-03d7-4aa6-af70-c42c80b06c08" />
Policy added successfully
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 37 19 PM" src="https://github.com/user-attachments/assets/474aaba3-e5b5-4d9f-83c5-fdd817c73a51" />

# Step 6:
Again Inside Assign master encryption key

Choose:

• Vault

• Encryption Key

And click Assign
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 40 05 PM" src="https://github.com/user-attachments/assets/3a5d6e3e-78cb-42f7-a928-60856509e59b" />
Our Key is Assign successfully to Object Storage Bucket

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 8 42 47 PM" src="https://github.com/user-attachments/assets/8bc173dd-5087-4ea2-9f23-5d960afe0073" />










