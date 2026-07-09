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

