# Steps to connect Object storage with compute
# Step 1 : Convert file in zip
Before uploading, it is best practice to bundle multiple files or directories into a single archive to maintain structure and speed up the transfer.

In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 1 35 52 PM" src="https://github.com/user-attachments/assets/b63aed66-2db4-4557-a391-529136b59d49" />
```
    tar -cvf <Target Name.tar> <Source>
 
    tar -cvf scripts23072026.tar scripts
```
This converts your scripts folder into a single .tar file.

In the screen below, you will find four tar files, which serve as backups for the scripts
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 07 24 PM" src="https://github.com/user-attachments/assets/756af519-a960-45c3-a303-69584055695e" />
Run this command to send file to bucket
```
        oci os object put -bn Test-bucket --file scripts23072026.tar 
```
However, we can observe an error indicating that the OCI command is not found.
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 11 41 PM" src="https://github.com/user-attachments/assets/3be1191c-d69f-4383-b777-0463651d9b67" />
# Step 2 : Download OCI cli package
This step ensures your Compute instance has the tools and identity configuration to communicate with OCI services.

Run below command to download OCI cli package

A) Install Python 3:
```
  sudo dnf install python3
```
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 15 58 PM" src="https://github.com/user-attachments/assets/7ecdce9b-ce97-4eba-93c5-7265f896726c" />

B) Install Pip:
```
sudo dnf install python3-pip
```

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 18 35 PM" src="https://github.com/user-attachments/assets/7123c092-dac7-4bf3-ba42-c7da7ef1cea7" />

C) Install OCI CLI:
```
   python3 -m pip install oci-cli  --upgrade
```
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 21 53 PM" src="https://github.com/user-attachments/assets/f3f2b705-ffc3-4bfb-be92-03546c678fc5" />

# D) Verify Installation:
```
  oci  -- version
```
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 25 50 PM" src="https://github.com/user-attachments/assets/14a815d9-654d-46a7-b126-5d153606df19" />

Again Run below command to send file in bucket
```
       oci os object put -bn Test-bucket --file scripts23072026.tar 
```
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 28 36 PM" src="https://github.com/user-attachments/assets/e1505e51-e91d-4a44-aa46-fd3c36090dac" />

Say yes (y) to create new config file

Say no (n) to creating through browser.

We will create through CLI.

• Always enter default location to save config file

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 31 38 PM" src="https://github.com/user-attachments/assets/1045be4a-0e8b-44a4-9c96-7a35b078aed7" />

Enter user's OCID: Click on username and Copy id from user profile
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 34 13 PM" src="https://github.com/user-attachments/assets/b3b2d640-2382-43c5-b6ae-3fb04568f14a" />

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 35 27 PM" src="https://github.com/user-attachments/assets/9922a579-0b4d-45da-8745-7a6594ae02e0" />

Enter tenancy's OCID: Click on Tenancy and copy id from Tenancy details
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 36 54 PM" src="https://github.com/user-attachments/assets/a864a463-6d18-4a84-
91a3-ee1c050c78e3" />

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 2 37 49 PM" src="https://github.com/user-attachments/assets/d96c411d-3efe-479a-8d23-f1ed3d122719" />

Enter region's name
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 10 23 PM" src="https://github.com/user-attachments/assets/01752839-58b8-4e1d-9b48-3968aa731c4b" />

• Enter default in below screen

• write default password (N/A)
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 10 23 PM" src="https://github.com/user-attachments/assets/01752839-58b8-4e1d-9b48-3968aa731c4b" />

Open .oci folder

view config file using cat command

Ensure that all the details are accurate and match what you initially entered while creating the configuration file.

1- go to cd /root/.oci/ folder

**2- ls -lrth to see details of files and folders inside **

3- cat config to see whats inside config directory

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 49 05 PM" src="https://github.com/user-attachments/assets/b03faaa9-2d07-48b5-9254-8b9573266974" />

Use the cat command to view the API public key and copy it into Notepad for later use.

```
      cat <filename>

     cat oci_api_key_public.pem
```

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 52 24 PM" src="https://github.com/user-attachments/assets/f7149bb0-6dc8-4f69-93eb-50a22349d9dc" />

# Step 3 : Setting Up API Key for OCI User
Navigate to Identity & Security --> domains --> choose default
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 56 11 PM" src="https://github.com/user-attachments/assets/a5a7b088-7bf1-4c8d-88b3-e752085d195a" />

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 58 44 PM" src="https://github.com/user-attachments/assets/0b1e7a13-b23a-458e-9072-48447264041b" />

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 3 59 24 PM" src="https://github.com/user-attachments/assets/ec9ba9b2-7d27-4874-a6b4-c562ff9c240e" />

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 4 00 11 PM" src="https://github.com/user-attachments/assets/5f4a1fe0-7ec9-4491-b991-a31b1c39bbbd" />

Paste the public key that we previously saved in Notepad, and click on Add
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 4 14 36 PM" src="https://github.com/user-attachments/assets/3fd87f73-2677-40c5-b756-c5c421328b8d" />

The following screen will appear after adding the API key

You can now verify that all the details in the tab match the ones we entered while creating the configuration file
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 4 15 59 PM" src="https://github.com/user-attachments/assets/4ffa08c4-ef71-4cf9-86f4-576d24d81f0f" />

The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.

Run below command to transfer file to bucket
```
     oci os object put -bn <bucket name> --file <file name>
     oci os object put -bn Test_bucket --file scripts23072026.tar
```
  
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 4 51 12 PM" src="https://github.com/user-attachments/assets/e6b5c77c-cabf-4896-9a20-98673d30e479" />

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 5 20 42 PM" src="https://github.com/user-attachments/assets/d0738930-fc62-49c0-835b-ca61621ce97b" />

As the user was an administrator, I had already created a policy to manage all resources in the tenancy.
However, if you encounter an error while uploading a file, it might be due to a lack of permissions. To address this, we created a policy that allows the user/group to manage objects in Compartment.
```
             allow service objectstorage <region> to manage object-family in compartment computecomp where target.bucket.name = <bucket name>
```
Now try to send file again to bucket,

As we can see, file is transferred in bucket successfully.

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 5 24 36 PM" src="https://github.com/user-attachments/assets/bc6945e9-b2fc-4552-a517-5358f64771cf" />














