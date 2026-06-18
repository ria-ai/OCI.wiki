# What is Instance?
An Instance in Oracle Cloud Infrastructure (OCI) is essentially a virtual or physical computer hosted in the cloud. Think of it as a remote server that you can rent to run applications, host websites, or process data without having to buy and maintain the physical hardware yourself.

# Step-By-Step Guide to Create Instance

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
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 00 07 PM" src="https://github.com/user-attachments/assets/6fe7d08c-acac-411a-95d3-1a12c6792171" />
7. Click on Next
<img width="1440" height="900" alt="Screenshot 2026-06-18 at 2 00 07 PM" src="https://github.com/user-attachments/assets/098a8ca9-f8b3-4168-b089-1aa5fc318b64" />
