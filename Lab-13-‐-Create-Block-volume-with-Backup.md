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
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 1 38 23 PM" src="https://github.com/user-attachments/assets/9efd810a-e604-4482-8e7c-c45573b0a638" />

3.Paste and run the commands. These commands log the instance into the OCI storage network.
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 1 56 44 PM" src="https://github.com/user-attachments/assets/3859f789-a6fb-4cc6-a352-ea9fb081d82e" />

4.Run lsblk on Linux to verify the new disk (e.g., sdb or sdc) is visible.
```
lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 1 58 25 PM" src="https://github.com/user-attachments/assets/ff425bb2-7a9a-4fac-a199-044e8016f041" />

5.We can run df –h command to check if this volume is showing or not. (It is still not showing so now we have to mount this volume to be ready to be used.)
```
df -h
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 03 12 PM" src="https://github.com/user-attachments/assets/69b4d897-63b6-43d1-a21d-ac1c253645fc" />

Mounting Block Volumes to Instance.

create new partition

1.format disk
Run fdisk /dev/sdb command and type m for help
```
    fdisk /dev/sdb
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 16 00 PM" src="https://github.com/user-attachments/assets/e3a80a40-3b2d-432c-b2fd-9bce1e964fd9" />

Type “n” to create a new partition

Press n to create new partition

Press p or enter key to create primary partition

Then add partition number

Then enter twice for 1st sector and last sector

select default and type "w"
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 21 12 PM" src="https://github.com/user-attachments/assets/8682fe62-62cf-479e-ac21-026cd8ef6b19" />

2.Create a Physical Volume
```
    pvcreate /dev/sdb1
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 23 41 PM" src="https://github.com/user-attachments/assets/d500c4a4-636e-490c-beb1-ba1930ef0c6c" />
To display the physical volume created
```
     pvdisplay /dev/sdb1
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 25 29 PM" src="https://github.com/user-attachments/assets/fcd9ee14-e306-4630-86b1-be78a5ecba74" />

3.Create a Volume Group
```
vgcreate vg_u01 /dev/sdb1
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 27 38 PM" src="https://github.com/user-attachments/assets/041e359f-f74c-40c5-81ad-6ad08987e9d0" />

Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent (PE).
```
   vgdisplay vg_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 29 24 PM" src="https://github.com/user-attachments/assets/c8497de4-a678-4c03-8ad3-28e776bf77b7" />

   
4.Create a logical volume and map it to our volume group
```
 lvcreate -l 12799 -n lv_u01 vg_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 36 00 PM" src="https://github.com/user-attachments/assets/df20ed6a-200b-4da9-951a-d97111c69fc5" />
The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of

approximately 51.2GB (12799 extents * 4MB per extent).

To check the size of created lv run lsblk
```
        lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 38 14 PM" src="https://github.com/user-attachments/assets/17a97683-d829-418a-b0cd-57f09afe3cdd" />
```
   ls -l /dev/mapper/vg_u01-lv_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 40 20 PM" src="https://github.com/user-attachments/assets/886b88cc-4325-4826-b41c-dd717d2302b0" />
Logical volume is created inside our volume group.
5.Format this logical volume using a file system
```
 mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
Create a Directory and mount the logical volume
```
      mkdir /u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 46 25 PM" src="https://github.com/user-attachments/assets/1cd305d9-ccbd-4b19-8958-5b11ff4713fb" />
Mount file system (etx4/xfs)
```
     mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 2 49 23 PM" src="https://github.com/user-attachments/assets/ecd9f688-466f-406e-860c-6aadb801ad35" />
Now we can see the logical volume is mounted.

6.Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.
```
  vi /etc/fstab
```
  
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 3 53 36 PM" src="https://github.com/user-attachments/assets/9d80bc90-10e0-4eea-8452-a9a48eb0b25d" />

add in last line of fstab file “/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2”
```
     /dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
```
and
```
 :wq!
```
To check mount is properly done or not
```
       mount -a
```
<img width="1440" height="900" alt="Screenshot 2026-07-09 at 6 56 58 PM" src="https://github.com/user-attachments/assets/f1404720-2fd9-41ba-aac2-8bf7a6e589ea" />

Then check disk

```
      df -h
```

<img width="1440" height="900" alt="Screenshot 2026-07-09 at 8 46 03 PM" src="https://github.com/user-attachments/assets/004c2fd0-16ce-4983-9389-2e127141def5" />
In last, reboot the server and again run df -h and check
```
df -h
```
<img width="1440" height="900" alt="Screenshot 2026-07-11 at 11 59 47 AM" src="https://github.com/user-attachments/assets/805689cc-1a93-4e01-894e-9f1bc041971e" />










