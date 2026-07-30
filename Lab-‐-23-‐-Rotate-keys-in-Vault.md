# Rotate Keys in OCI Vault
Key Rotation in Oracle OCI Vault is the process of creating a new version of an existing encryption key while keeping the same key resource active. It improves security by reducing the long-term use of a single key. After rotation, new data is encrypted using the latest key version, while older encrypted data continues to work normally without affecting applications or services.

# What is Key Rotation?
Key Rotation means:

• Creating a new version of an encryption key

• Making the newest version active

• Continuing support for older encrypted data

Instead of deleting the old key, OCI Vault creates:

Version 1

Version 2

Version 3

Each version belongs to the same master key resource.

Purpose of Key Rotation

Key rotation is used to:

• Improve security

• Reduce long-term exposure of keys

• Protect against compromised keys

• Meet compliance requirements

• Follow enterprise security standards

Organizations rotate keys regularly to minimize damage if a key is leaked or attacked.

# Why Key Rotation is Important
If one encryption key is used for many years:

• attackers get more time to target it

• security risk increases

• compliance requirements may fail

Rotating keys regularly limits how long a key is active.

Example Without Rotation

Same Key Used for 5 Years ↓ Higher Risk if Key Leaks

Example With Rotation

Year 1 → Version 1

Year 2 → Version 2

Year 3 → Version 3

Risk is reduced because newer keys replace older ones.

How Key Rotation Works in OCI Vault

OCI Vault uses key versioning.

# When rotation occurs:
• OCI creates a new key version

• The newest version becomes active

• Old versions remain available for decryption

Complete Rotation Flow

Application ↓ OCI Vault ↓ Key Version 1 → Old Data

Key Version 2 → New Data ↓ Encrypted Storage

# Key Versioning
OCI Vault does not usually replace or delete the old key during rotation.

Instead:

• Multiple versions are maintained

• New encryption uses latest version

• Old encrypted data uses previous versions

This ensures:

• no data loss

• no application downtime

• backward compatibility

# Types of Key Rotation in OCI Vault
# 1. Manual Key Rotation
In manual rotation:

• Administrator rotates the key manually

The admin:

• opens the Vault

• selects the key

• creates a new version

Advantages of Manual Rotation
• Full administrative control

• Suitable for planned maintenance

• Better for sensitive environments

Disadvantages of Manual Rotation
• Requires manual effort

• Risk of human error

• Rotation may be forgotten

# 2. Automatic Key Rotation
OCI automatically rotates keys based on a schedule.

Example:

Every 90 Days

OCI creates new versions automatically.

Advantages of Automatic Rotation
• Improves consistency

• Reduces manual effort

• Helps compliance

• Better security practice

Disadvantages of Automatic Rotation
• Less manual control

• Requires proper monitoring

OCI Services That Use Key Rotation

OCI Vault integrates with:

• Block Volume

• Boot Volume

• Object Storage

• Databases

• File Storage

• Kubernetes Secrets

• OCI Functions

Security Benefits of Key Rotation

1. Reduces Key Exposure

Keys are not used forever.

2. Limits Damage from Compromise

If an old key leaks:

• future encryption uses newer keys

3. Improves Compliance

Supports standards like:

• PCI-DSS

• HIPAA

• ISO

• Enterprise security policies

4. Better Security Lifecycle Management

Regular rotation improves overall encryption hygiene.

# What Happens After Rotation?
Existing Data

Old encrypted data still uses old version for decryption

New Data

New encryption operations use newest key version

Common Key Rotation Schedule
Organizations commonly rotate keys:

• Every 30 days

• Every 60 days

• Every 90 days

• Every 180 days

• Annually (depending on security policy)

Benefits of Key Rotation

• Stronger security

• Better compliance support

• Reduced attack risk

• Secure encryption lifecycle

• Improved key management

# Steps to Rotate Keys in OCI Vault
# Step 1:
Open the required Vault
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 3 33 16 PM" src="https://github.com/user-attachments/assets/273753f5-5058-47b8-968d-3de55622f855" />
# Step 2:
Go to:

Master Encryption Keys

Select the key you want to rotate

Click on 3 dots ( … )

Click on rotate key
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 3 44 15 PM" src="https://github.com/user-attachments/assets/35d99104-d5ce-4b70-bd6b-9236ba0f951a" />

# Step 3:
Create New Version

OCI automatically creates a new key version

Verify the latest key version status is:
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 3 46 03 PM" src="https://github.com/user-attachments/assets/38a6434d-b8d9-4b23-9d20-ab37a9a495d4" />

