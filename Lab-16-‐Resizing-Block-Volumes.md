# Resizing Block Volumes in OCI (Step-by-Step)
1.Go to OCI Console → Block Volumes
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 40 53 AM" src="https://github.com/user-attachments/assets/fc5e6eef-e86a-4bf3-a63c-ffd2910d7796" />

2.Select your Block Volume

3.Click Edit
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 43 35 AM" src="https://github.com/user-attachments/assets/ebb5d666-e7b0-4949-ac32-59e11ae0c8d4" />

4.Enter the new size (GB)

5.Click Save Changes
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 46 19 AM" src="https://github.com/user-attachments/assets/5c0b21ac-00a9-42c0-9f6d-2a2fdaee2a1a" />
This increases size at cloud level only.

# Step 2: Increase Disk Size 
We will receive a rescan commands that needs to be run in PuTTY to increase the size of the block volume after you select Save Changes in the Edit Size or Performance dialog, and you can copy them from that dialog.
# Rescanning the disk for volumes attached to Linux-based instances
For volumes attached to Linux-based instances,run the following commands rescan the disk for a block volume:
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 49 16 AM" src="https://github.com/user-attachments/assets/42746d13-677f-45c4-a701-d9f9f734a38e" />

Before running the rescan, verify the current size of the block volume to establish a baseline.

Check current disk size:
```
lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 09 46 PM" src="https://github.com/user-attachments/assets/3709890f-c8f8-409c-a636-e6b4d31d88cf" />
To check the current size of the specific disk we want to increase
```
lsblk -ap /dev/sdb | head -2
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 12 41 PM" src="https://github.com/user-attachments/assets/bbe1a422-3802-4007-bc26-b0a1c1bcd9d6" />
Run rescan commands:
Now, run the rescan commands (modified for your specific disk or as per requirement, e.g., sdb):
```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 20 38 PM" src="https://github.com/user-attachments/assets/b160a3a7-f07a-4283-a386-ab4f0baaf179" />
Verify disk size updated:
```
   lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 23 01 PM" src="https://github.com/user-attachments/assets/9c3232e9-5c92-4024-beb8-72c60490fad1" />

# Step 3: Check Partition
```
   sudo parted /dev/sdb print
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 25 11 PM" src="https://github.com/user-attachments/assets/38782c34-a0e0-4d63-a998-6789a6614a56" />
At this stage, the output will likely show the partition size is still the original size.

# Step 4: Extend Partition
```
 sudo growpart /dev/sdb 1
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 27 59 PM" src="https://github.com/user-attachments/assets/776d102d-be6f-4f52-b562-2315a091dc9b" />
Verify partition:
Now size of the partition is increased
```
  sudo parted /dev/sdb print
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 31 20 PM" src="https://github.com/user-attachments/assets/1d0db6b0-b08d-44cc-9f4b-58e905dbe7fe" />
Run lsblk to verify
```
  lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 33 27 PM" src="https://github.com/user-attachments/assets/24bd26bf-eb1d-4bc3-90b5-5f30f2ff015d" />
Partition size is now increased.

# Step 5: Check Logical Volume
```
     lvdisplay -am /dev/mapper/vg_u01-lv_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 36 00 PM" src="https://github.com/user-attachments/assets/06763a37-a2a6-4742-81bd-350dd5ff3055" />
Logical Volume (LV) still unchanged.

# Step 6: Resize Physical Volume (PV)
```
     pvresize /dev/sdb1
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 38 22 PM" src="https://github.com/user-attachments/assets/3f37fabb-dc49-43f0-b0e5-906bd6a53f5a" />
```
      pvdisplay /dev/sdb1
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 39 57 PM" src="https://github.com/user-attachments/assets/a876bea4-a77d-4e63-856c-73a656861854" />
Physical volume still displays the old volume in allocated PE.

# Step 7: Check Volume Group to see the newly available "Free PE":
```
   vgdisplay vg_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 43 23 PM" src="https://github.com/user-attachments/assets/c0464b3e-e358-430e-8106-25a81b6c13b9" />
You will see Free PE available

As we can see below, Logical volume is still not increased
```
    df -h
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 46 35 PM" src="https://github.com/user-attachments/assets/8272998b-2d0f-4c97-a858-99fb5222d3b0" />
```
    lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 48 10 PM" src="https://github.com/user-attachments/assets/4df1e774-9df5-4da3-9f1f-a4a91e42a17c" />

# Step 8: Extend Logical Volume (LV)
```
    lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 50 06 PM" src="https://github.com/user-attachments/assets/50f8fe1b-915e-493c-a01d-1c1b76959a2e" />
Now Logical Volume is increased.
```
    lsblk
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 51 44 PM" src="https://github.com/user-attachments/assets/38019fdf-8b0e-4626-b040-dc249b168899" />
But df –h still shows the old value
```
       df -h
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 53 45 PM" src="https://github.com/user-attachments/assets/85b3c9eb-1193-4181-bc72-880539ce25eb" />

# Step 9: Resize Filesystem (FINAL STEP)
Without this, df -h will still show old size.

For EXT4:
```
    resize2fs /dev/mapper/vg_u01-lv_u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 56 45 PM" src="https://github.com/user-attachments/assets/2692e8ba-0843-44c3-9577-4c6c9590bc95" />

For XFS (if applicable):
```
      xfs_growfs <mount_point>
```
# Step 10: Verify Final Size
```
   df -h
```
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 2 59 47 PM" src="https://github.com/user-attachments/assets/edfb9fc0-6d91-49c6-9ff1-b11b38ed1b9d" />
The logical volume and filesystem should now reflect the new size configured in the OCI Console.













