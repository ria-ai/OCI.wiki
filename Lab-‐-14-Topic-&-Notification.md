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

1..On the left side of the screen, ensure you have selected the correct Compartment(always choose on the root) where you want the Topic to reside.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 04 40 AM" src="https://github.com/user-attachments/assets/111c5c48-ac97-48ac-91fe-c69b5b2a70f4" />
```
 Note: It is a best practice to organize resources into  the root compartment.
```
# Step 3: Create the Topic

1.Click the Create Topic button.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 11 52 AM" src="https://github.com/user-attachments/assets/8a55aab1-1364-436b-a24f-7e6d78e6a832" />
2.In the dialog box, enter the following:
o Name: Give it a clear, descriptive name (e.g., Network_Alarms_Topic).

o Description (Optional): Briefly explain what this topic is for.

3.Click Create. Your topic will now appear in the list with an "Active" status.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 10 29 AM" src="https://github.com/user-attachments/assets/fc1862b0-be8a-478a-bd41-57a99a4d0d59" />

# Step 4: Add a Subscription (The Endpoint)
1.Click on the Name of the topic you just created.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 25 01 AM" src="https://github.com/user-attachments/assets/1b8e0e74-164a-4c8d-9e28-1762b17a9f16" />
2.Click Create Subscription.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 26 44 AM" src="https://github.com/user-attachments/assets/9b61c44b-0086-43d8-a68e-f7bd7da09013" />
3.Select a Protocol (e.g., Email).

4.Enter the Value (e.g., your email address).

5.Click Create.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 28 08 AM" src="https://github.com/user-attachments/assets/e3c5555b-3a0c-4778-8314-f9b4fecf08cc" />

# Step 5: Confirm the Subscription (Crucial)
1.If you chose Email or SMS, the status will initially be Pending.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 30 49 AM" src="https://github.com/user-attachments/assets/a8501914-6579-4142-b576-3933d9402f8d" />
2.Check your inbox for a "Notification Subscription Confirmation" email from Oracle.

3.Click the Confirm Subscription link in that email.

4.Refresh your OCI Console; the status should now change to Deleted (if rejected) or Active.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 32 04 AM" src="https://github.com/user-attachments/assets/bb14b161-2d14-4af0-aad3-db191286d6c8" />








