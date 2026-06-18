# What is Instance?
An Instance in Oracle Cloud Infrastructure (OCI) is essentially a virtual or physical computer hosted in the cloud. Think of it as a remote server that you can rent to run applications, host websites, or process data without having to buy and maintain the physical hardware yourself.

# # Step-By-Step Guide to Create Instance

# # Step 1: Access the Console

1.Log in to your OCI Cloud Console.

2.Open the Navigation Menu (the "burger" icon in the top-left).

<img width="1440" height="900" alt="Screenshot 2026-06-18 at 10 45 56 AM" src="https://github.com/user-attachments/assets/d700d934-9baa-4706-bdbc-66786917539f" />

3.Select Compute and then click Instances.
4.Click the Create Instance button.
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 10 46 34 AM" src="https://github.com/user-attachments/assets/c5946137-de77-47b3-8619-84624992a1b9" />

# Step 2: Basic Information
1.Fill up the basic informations (Name and compartment)
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 10 48 28 AM" src="https://github.com/user-attachments/assets/a455464b-8e81-4725-9b34-fe542e8ee8d0" />
2.Select AD1
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 10 48 28 AM" src="https://github.com/user-attachments/assets/7c663023-01e7-437c-b846-f9dce9edb481" />

# Advance Option-
# Capacity type:
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 10 58 50 AM" src="https://github.com/user-attachments/assets/e3b49d88-a112-469e-adcf-62eba5fc4822" />

Usually by default we select On-demand capacity.

On-demand capacity:

The "standard" option. You pay for what you use, and Oracle guarantees the resources are yours until you stop the instance. It's the most common choice for general workloads. Preemptible capacity: The "budget" option. It is significantly cheaper (up to 80% off), but Oracle can "reclaim" (delete) the instance at any time if they need the capacity for other users. Great for testing or batch jobs that can be interrupted.

Capacity reservation:

Use this if you have already "pre-paid" or reserved a specific amount of capacity in an Availability Domain. It ensures that even during high-demand periods, your instance will always have a spot to start.

Dedicated host:

Your instance runs on a physical server that is not shared with any other customers. This is usually for high security, specific compliance requirements, or strict software licensing needs.

Compute cluster:

This places the instance on a high-speed, low-latency network (RDMA). This is specifically for massive workloads like AI training or scientific simulations where multiple instances need to talk to each other incredibly fast.

4.Image and Shape: Click Change Image to choose OS and Version(Oracle Linux is the default).
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 11 02 32 AM" src="https://github.com/user-attachments/assets/0fb62dce-80c0-4559-be5f-066af819287f" />

<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 42 00 PM" src="https://github.com/user-attachments/assets/99b8ce31-54a3-4614-85cd-438ce9533e92" />

5.Click Change Shape to choose your CPU/RAM configuration.
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 11 31 20 AM" src="https://github.com/user-attachments/assets/bf4afa80-778d-41cd-b0b7-675064d09a44" />

6. Click on Next
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 11 32 49 AM" src="https://github.com/user-attachments/assets/611961f4-42c3-4432-bba2-b37599f5b07d" />
7. Click on Next
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 00 07 PM" src="https://github.com/user-attachments/assets/098a8ca9-f8b3-4168-b089-1aa5fc318b64" />

# Step 3: Networking
VCN: Select the Virtual Cloud Network you created earlier.

Subnet: Select a subnet.

o Choose a Public Subnet if you want to access the instance via the internet.

o Choose a Private Subnet for internal-only databases or backend services.
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 04 51 PM" src="https://github.com/user-attachments/assets/1e5992b5-2d78-4776-9ca2-2db75a69fe55" />

Public IP: Ensure Assign a public IPv4 address is selected if you need internet access.
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 06 51 PM" src="https://github.com/user-attachments/assets/5ff7e1b0-455d-43cc-87d6-200cbf7c7598" />
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 08 06 PM" src="https://github.com/user-attachments/assets/4da4f519-926a-4dd0-8d61-9b8244fe8935" />

# Step 4: Authentication (The Key Step)
1.Add SSH Keys: For Linux, you need a key pair to log in.
o Select Generate a key pair for me. Download Private key and Public key.
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 08 44 PM" src="https://github.com/user-attachments/assets/12694838-da3f-4e20-a25b-02b77405355b" />

# Step 5: Storage
Boot Volume (C drive in laptop/computer.)
1. Choose Boot volume and block volume
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 13 41 PM" src="https://github.com/user-attachments/assets/ab4de28e-aeb1-4f82-8a93-58d3f26eb29d" />

# Step 6: Finalize
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 13 53 PM" src="https://github.com/user-attachments/assets/94990420-9932-42b2-811c-eef97c23b22d" />
Click on create
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 14 24 PM" src="https://github.com/user-attachments/assets/8011913d-0e0f-436a-8039-680e6c927e8c" />
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 16 27 PM" src="https://github.com/user-attachments/assets/c7389983-dd0f-4cd8-a5a9-0c011eb795b3" />





