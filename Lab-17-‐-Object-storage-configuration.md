# What is Object Storage?
Object Storage is used to store unstructured data like:

• Backups

• Images & videos

• Logs

• Large files

It works using buckets (like folders) where objects (files) are stored.
# Prerequisites: IAM Policies
Before you can create a bucket, your user group needs the correct permissions. Policies in OCI are written at the compartment or tenancy level.

• To manage everything (Full Control):
```
    Allow group <Group_Name> to manage object-family in compartment <Compartment_Name>
```
• To just upload and view (Restricted):
```
    Allow group <Group_Name> to use object-family in compartment <Compartment_Name>
```
# Step-by-Step guide: Create Bucket
## Step 1: Login to OCI Console
• Go to → Storage → Object Storage & Archive Storage → Buckets
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 20 38 AM" src="https://github.com/user-attachments/assets/e1b1522b-a784-4e81-aa4b-14efb97cba6a" />
• Create Bucket

• Select Compartment

o Choose your working compartment (important)

• Click Create Bucket

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 22 36 AM" src="https://github.com/user-attachments/assets/1d7d04e5-5b44-468a-bc2a-f9d2199436e5" />
Fill details:

• Bucket Name

• Bucket Scope: Namespace (recommended) and Region

o Namespace: Every OCI tenancy has a unique, system-generated "Namespace" that spans all compartments. You’ll need this name if you ever use the API or CLI.

• Storage Tier: Standard and Archive

o Choose Standard (recommended for practice)

Standard Storage (Hot Storage)
This is the default tier designed for data you need to access frequently and immediately.

• Access Time: Instant. There is no delay when you click download or read a file.

• Best Use Cases:

Hosting website images or videos.

Active log files for real-time monitoring.

Data being processed by big data or analytics applications.

• Cost: Higher storage cost per GB, but generally lower or no costs for data retrieval.

Archive Storage (Cold Storage)
This is a budget-friendly tier designed for data that is rarely accessed and needs to be kept for long periods (compliance, backups, etc.).

• Access Time: Not instant. Before you can download a file, you must "Restore" it. This process can take anywhere from minutes to hours depending on the object size.

• Best Use Cases:

1.Offsite backups or disaster recovery data.

2.Regulatory data that must be kept for several years but is almost never viewed.

3.Raw "historical" data that isn't needed for daily operations.

• Cost: Very low storage cost per GB. However, you are often charged for "restoring" the data, and there is usually a minimum retention period (e.g., 90 days). If you delete the data before that time, you might still be charged for the full 90 days.

• Enable auto-tiering

• Encryption:

o Oracle-managed key (default)

• Click Create
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 27 07 AM" src="https://github.com/user-attachments/assets/16242781-26a1-40c8-8392-408e89eabb86" />
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 27 49 AM" src="https://github.com/user-attachments/assets/c6bd0948-8d74-43fe-9b35-bc507f8e48e1" />
# Step 2. Upload Object (File)
Steps:

1.Open your bucket

2.Click Upload
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 43 26 AM" src="https://github.com/user-attachments/assets/8fcde0ba-ead9-4710-9b3c-cea48bcf5846" />
3.Select file

4.Click Upload Object

5.And Click next
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 52 06 AM" src="https://github.com/user-attachments/assets/cd842a39-943c-44ab-a031-69248f449a64" />
6.Then click upload Objects
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 54 34 AM" src="https://github.com/user-attachments/assets/17367284-b713-41d7-867b-0f570652f7f6" />
# Step 3: Create Pre-Authenticated Request (PAR)
A PAR allows users to access or upload objects without having OCI credentials. It is a time-limited, secure URL. Used to share private objects securely without login.

Steps:

1.Open Bucket

2.Go to Management

3.Go to Pre-Authenticated Requests

4.Click Create Pre-Authenticated Request
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 58 58 AM" src="https://github.com/user-attachments/assets/bf50f94c-9b27-4708-b607-cd066953caf0" />
Fill details:

• Name

• Pre-authenticated request target:

Bucket (all objects) : This option creates a request that grants access to every object currently stored within the entire bucket

Object (specific file) : This option creates a request that applies strictly to one specific individual file or object.

Objects with prefix : This option creates a request that applies to all objects whose names begin with a specific string or folder path.

• Access type:

Permit object reads: This allows the user to view or download objects, but they cannot upload new files or modify existing ones.

Permit object writes: This allows the user to upload new objects to the bucket, but they cannot see or download what is already there.

Permit object reads and writes: This provides full access to both download existing data and upload new data using the same request URL.

• Expiration date → must set

Click Create pre-authenticated request
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 11 03 31 AM" src="https://github.com/user-attachments/assets/46af0ae8-4faf-4bdb-b96a-3d92c5c1d318" />
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 11 06 18 AM" src="https://github.com/user-attachments/assets/db1d42b5-adef-4571-93f5-e26947ebb76d" />
After clicking on Create Pre-Authenticated Request, a tab will appear on the screen containing a Pre-Authenticated Request URL address. You need to copy and save that URL because it will not be shown again.
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 11 07 49 AM" src="https://github.com/user-attachments/assets/18b7857b-9ff2-4f07-b982-1892a982969d" />
Just share this URL with the person you want to give access to for that particular object. They only need to copy that address and paste it into Google to open the object. They can execute read/write actions depending on the access type given to them.
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 11 14 04 AM" src="https://github.com/user-attachments/assets/c41aebb9-b6dc-40d3-af81-fc0ab498379d" />
# Step 4: Create Lifecycle Rule
Lifecycle management helps you reduce costs by automating the movement or deletion of data. Automate storage cost management.

Steps:

1.Open Bucket

2.Go to policies

3.Go to Lifecycle Policy Rules

4.Click Create Rule
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 11 17 42 AM" src="https://github.com/user-attachments/assets/2b54061c-fcf5-4b62-bcbd-947020736f16" />
Fill Details:

• Name

• Target:

o Objects : This targets the actual files stored in your bucket, allowing you to automatically transition them to different storage tiers or delete them after a set time.

o Uncommitted multipart uploads : This targets failed or incomplete file uploads that are taking up space; the rule can automatically clean these up to prevent unnecessary storage costs.

• Lifecycle Action:

o Move to Archive

o Delete

• Condition:

o Age (days) → e.g., 30

<img width="1440" height="900" alt="Screenshot 2026-07-23 at 11 20 04 AM" src="https://github.com/user-attachments/assets/4c0bc550-34ed-4934-b6ab-479df13136f1" />

# Step 5: Create Retention Rule
Retention rules are for Compliance and Security. They prevent objects from being deleted or modified, even by an administrator. Protect objects from deletion/modification (compliance/legal use)

Steps:

1.Open Bucket

2.Go to Policies

3.Go to Retention Rules

4.Click Create Retention Rule
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 1 18 37 PM" src="https://github.com/user-attachments/assets/dc53fd30-8329-4760-a2a0-c5b07682c3d9" />
Fill Details:

• Name

• Retention rule type:

o Time-bound : This rule protects objects for a specific duration (e.g., 5 years), preventing any deletion until the time expires. It is commonly used to meet regulatory requirements for data that must be kept for a set period.

o Indefinite : This rule prevents the deletion or modification of objects for an unspecified amount of time. The data remains protected until an administrator explicitly deletes the rule itself.

• Retention duration:

The retention duration that you specify is applied to each object individually, and is based on the object's last modified timestamp.

Click Create
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 1 21 03 PM" src="https://github.com/user-attachments/assets/c76449f1-6b06-417a-a341-a3fa53061639" />
Optional: Lock the Rule

• After testing, you can click Lock

• After locking:

o Cannot delete objects before expiry

o Cannot modify rule

VERY IMPORTANT

• Once locked, rule cannot be removed or changed














