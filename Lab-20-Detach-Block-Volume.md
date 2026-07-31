# Step 1 : Detach Block Volume
Before detaching the Block volume, Please use the steps below to confirm the block volume data on the new instance.

1.Add a test file in the mounted folder /u01

2.Display the total size of the current directory in a human-readable format
```
du -sh /u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 03 35 AM" src="https://github.com/user-attachments/assets/75335e2d-b5ac-4bd8-8d53-6d6788a5c486" />

Run below commands before unmounting block volume
```
lsblk
```
```
df -h
```
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 06 42 AM" src="https://github.com/user-attachments/assets/14fc0632-277d-4527-9db6-2c9b5f261170" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 10 00 AM" src="https://github.com/user-attachments/assets/349716b2-e657-4ee6-b8d2-bb0029e62276" />

Now unmount block volume which is currently mounted at the /u01 directory
```
umount /u01
```
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 13 08 AM" src="https://github.com/user-attachments/assets/8ea4daba-1cf9-49ca-8627-e1e5dabd253b" />
Again run below commands to check volume unmounted or not?

```
lsblk
```

```
df -h
```

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 29 14 AM" src="https://github.com/user-attachments/assets/45a27139-f1b0-49c0-a738-736438f7409d" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 32 12 AM" src="https://github.com/user-attachments/assets/463ab5d2-88be-4f93-8071-6f30c833c98d" />
Since the mounted folder is not visible, but the volume is still present, we will execute the iSCSI detach command in PuTTY.

open that particular attached BV in OCI Go to three dots,

select iSCSI commands & information and copy disconnect command.

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 35 18 AM" src="https://github.com/user-attachments/assets/922a95fe-9021-4f19-b0bc-d1f598870b57" />

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 36 33 AM" src="https://github.com/user-attachments/assets/868c5d7f-e06b-4d72-9fe6-e8d0853c2724" />
Run the iSCSI detach command in putty

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 39 38 AM" src="https://github.com/user-attachments/assets/3fcdbc48-5ad0-4b5e-9a0f-2aa0005ae09b" />
and again run lsblk command to check
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 10 39 38 AM" src="https://github.com/user-attachments/assets/af4064b3-2747-4195-86db-9c7982711b47" />
so, now block volume is not showing.

Before detaching the volume in OCI, we'll remove the last line from the fstab file that was added during mounting.

<img width="1440" height="900" alt="Screenshot 2026-07-30 at 11 01 24 AM" src="https://github.com/user-attachments/assets/ff602d25-d11a-4893-bc01-29870fc28f43" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 11 05 38 AM" src="https://github.com/user-attachments/assets/8ce4a84b-9d6e-4e30-ba43-71b51fbfb326" />
Finally we will detach block volume in OCI
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 11 15 21 AM" src="https://github.com/user-attachments/assets/991596e6-0007-41bd-910f-ed344d15200c" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 11 16 48 AM" src="https://github.com/user-attachments/assets/2363dcf2-c793-43d1-8531-b571c1efd50c" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 11 17 36 AM" src="https://github.com/user-attachments/assets/4a7c259e-e4a0-4363-b989-7c813db1f50e" />
so, Block volume is detached now.






