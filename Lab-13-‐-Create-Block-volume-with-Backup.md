# Step-By-Step Guide

# 1. Login & Navigate
1.Login to OCI Console

2.Go to: Menu → Storage → Block Storage → Block Volumes
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 14 15 AM" src="https://github.com/user-attachments/assets/2dcdb3db-0a9c-4cb8-9ee9-7087188ed383" />

Create Block Volume
1.Click “Create Block Volume”
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 20 45 AM" src="https://github.com/user-attachments/assets/c6357753-0963-4ce6-8aa4-11036736cc92" />

2.Fill details:
o Name → e.g., Bastion_Block_Volume

o Compartment → Select your compartment

o Availability Domain (AD) → Same as your instance

<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 23 49 AM" src="https://github.com/user-attachments/assets/e777133c-268a-4434-b47a-ac49a5d54468" />

3.Volume Size and Performance:
o Select Custom

o Specify the size in GB (e.g., 50 GB).

o Select Custom

<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 27 21 AM" src="https://github.com/user-attachments/assets/7c03ad15-008d-4ec3-b70e-3595cbeda973" />

Configure the Backup Policy

There are two ways to handle backups in OCI: Policy-based (automated) or Manual.

Option A: Policy-Based Backups (Recommended)

This is the most efficient way to ensure consistent protection.

1.In the Create Block Volume screen, scroll down to the Backup Policy section.

2.Select a Bronze, Silver, or Gold Oracle-defined policy:

o Bronze: Monthly full backups.

o Silver: Weekly incremental backups + monthly full.

o Gold: Daily incremental backups + weekly/monthly full.
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 30 11 AM" src="https://github.com/user-attachments/assets/7e644304-1b5d-419e-a556-c2eebed4397e" />

3.Alternatively, you can create a User Defined Policy if you need a specific retention window.

Option B: Manual Backup

If you have already created a volume and want a one-time backup:

1.Go to the Block Volume Details page.

2.Click Create Manual Backup.

3.Choose between an Incremental (changes since last backup) or Full backup.

4.Encryption: By default, OCI uses Oracle-managed keys, but you can use your own Vault keys if preferred.

<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 32 50 AM" src="https://github.com/user-attachments/assets/7ac1d73b-1e3a-420a-8d2c-54774ef855da" />

5.Click Create Block Volume
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 36 19 AM" src="https://github.com/user-attachments/assets/c5591934-dc00-421d-8335-b97eea728a49" />

# 2. Attach Block Volume to Instance
Option 1 : Attach Volume

1.Open created Block Volume

2.Click “Attach to Instance”
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 47 46 AM" src="https://github.com/user-attachments/assets/6b81d935-b8a0-4227-93a9-6a54d246dc7d" />
3.Select:
o Attachment type → iSCSI (default)

o Access Type

o Instance
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 52 03 AM" src="https://github.com/user-attachments/assets/49578377-563a-4853-ad57-245fd3fb83da" />
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 10 52 03 AM" src="https://github.com/user-attachments/assets/7300c456-dc36-4df4-9016-2d816cdf31e0" />

4.Click Attach
Option 2:

Once the volume is "Available," you must attach it to your compute instance:

1.Go to Compute > Instances and select your instance.

2.Under Storage, click Attached Block Volumes.

3.Click Attach Block Volume.
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 11 02 06 AM" src="https://github.com/user-attachments/assets/da84dee4-b0f7-49e7-ad35-03ad95147924" />
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 11 02 48 AM" src="https://github.com/user-attachments/assets/84608fff-46b5-4013-9297-7bc5b1609e62" />

4.Select the volume you just created

5.choose the attachment type (typically iSCSI or Paravirtualized).

6.Choose access

7.Click attach
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 11 06 38 AM" src="https://github.com/user-attachments/assets/d16f301d-0c11-4f94-9479-265396760fa7" />
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 11 07 16 AM" src="https://github.com/user-attachments/assets/a69cc7d8-c14b-4ecc-b409-6a10ae0c2507" />

<img width="1440" height="900" alt="Screenshot 2026-07-09 at 11 07 16 AM" src="https://github.com/user-attachments/assets/c05172de-fb75-430d-87d4-e7c8420eb400" />

# 3. Connect inside Instance (Linux)

Once the volume is "Available," you must attach it to your compute instance:

On the Attached Block Volumes list, click the three dots (menu) next to your volume and select iSCSI Commands & Information.
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 12 07 02 PM" src="https://github.com/user-attachments/assets/4088adda-01c4-4fb2-9fe7-3b7c19b4dc3e" />

Copy the Attach Commands

<img width="1440" height="900" alt="Screenshot 2026-07-09 at 12 09 42 PM" src="https://github.com/user-attachments/assets/6b3bb4e7-4355-4594-896b-f50c709f2eff" />

# 4. Attach Block Volume via Putty

1.Log in to your instance via SSH in Putty.

2.Run lsblk command to check the existing volumes in the server
```
lsblk
```




