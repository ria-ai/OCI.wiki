# Topic:
A logical communication channel or "hub" used to group and collect messages. It acts as the central point where publishers (like Alarms or Events) send messages and where subscribers listen for updates.

# Notification:
The actual message or alert broadcast through the service. It is a managed "Publish/Subscribe" (Pub/Sub) system that delivers these messages to distributed endpoints (such as Email, Slack, or SMS) to inform users or trigger automated workflows.

# When to Use It
# Monitoring Alerts:

Get notified when CPU usage is high or a database is down.

# Infrastructure Changes:

Get an alert when someone deletes a resource or changes a security rule.

# Automation:

Automatically scale resources or trigger backups by linking a notification to an OCI Function.

# Step-By-Step Guide

1.Log in to your OCI Console.

2.Open the Navigation Menu (the "hamburger" icon in the top left).

<img width="1440" height="900" alt="Screenshot 2026-07-16 at 9 59 05 AM" src="https://github.com/user-attachments/assets/9c8ff1b0-8b69-4137-ae01-95883268dfc3" />
3.Go to Developer Services. Under the Application Integration section, select Notifications.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 00 59 AM" src="https://github.com/user-attachments/assets/2649e475-b0b1-4c71-8710-fc661b63dce3" />

# Step 2: Choose the Correct Compartment

1..On the left side of the screen, ensure you have selected the correct Compartment where you want the Topic to reside.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 04 43 AM" src="https://github.com/user-attachments/assets/0c1609d1-933a-4b48-a7fb-fb497798d895" />
```
 Note: It is a best practice to organize resources into specific child compartments rather than the root compartment.
```
# Step 3: Create the Topic

1.Click the Create Topic button.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 08 38 AM" src="https://github.com/user-attachments/assets/51c3c4e9-d858-405f-a71d-1660d193025b" />
2.In the dialog box, enter the following:
o Name: Give it a clear, descriptive name (e.g., Network_Alarms_Topic).

o Description (Optional): Briefly explain what this topic is for.

3.Click Create. Your topic will now appear in the list with an "Active" status.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 17 14 AM" src="https://github.com/user-attachments/assets/7c9f542e-ac96-466c-85dc-2a920afc814d" />

# Step 4: Add a Subscription (The Endpoint)
1.Click on the Name of the topic you just created.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 19 26 AM" src="https://github.com/user-attachments/assets/aa7f3ac6-8521-48e5-bcd9-39318bd829b1" />
2.Click Create Subscription.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 23 07 AM" src="https://github.com/user-attachments/assets/87a8c70b-c193-45f9-9187-c4b8ae291e59" />
3.Select a Protocol (e.g., Email).

4.Enter the Value (e.g., your email address).

5.Click Create.

# Step 5: Confirm the Subscription (Crucial)
1.If you chose Email or SMS, the status will initially be Pending.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 25 44 AM" src="https://github.com/user-attachments/assets/cccdccaa-770a-4bed-9ecc-e6b5e142b277" />
2.Check your inbox for a "Notification Subscription Confirmation" email from Oracle.

3.Click the Confirm Subscription link in that email.

4.Refresh your OCI Console; the status should now change to Deleted (if rejected) or Active.
<img width="1440" height="900" alt="Screenshot 2026-07-16 at 10 30 18 AM" src="https://github.com/user-attachments/assets/9cdc211c-cda2-499c-b5ef-3d5ad896efe5" />








