# Network component alert 

# Event (Events Service)

An Event is generated instantly when a specific action or change occurs in OCI resources.

It is stateless (trigger happens once per action)

# Event Use Cases (Activity Monitoring)

Instance start/stop

Resource creation/deletion

IAM changes (user/policy)

Security alerts

Focus: Actions & Changes

# Step-By-Step Guide

# Step 1:

1.Log in to the OCI Console.

2.Open the Navigation ( ☰ ) Menu > Observability & Management.

3.Under Events Service, select Rules.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 3 22 45 PM" src="https://github.com/user-attachments/assets/562ee58f-8133-499a-87d4-ff690f5098ab" />

# Step 2: Set the Event Conditions

1. Click Create Rule.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 3 29 24 PM" src="https://github.com/user-attachments/assets/e478024f-0e85-4322-8663-62fdd512485e" />

* Display Name: Network_health_issue.

* Description: network_health_issue.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 3 38 14 PM" src="https://github.com/user-attachments/assets/233a5e27-d9ba-4697-b02d-2d0c8dc92917" />

2.In the Rule Conditions section:

o Condition: Event Type.

o Service Name: Networking.

o Event Type: Select the following from the list:

 Security List - Update Begin

 Route Table - Update Begin

 Network Security Group - Update Begin

# Step 3: Define the Action (Notification)

This tells OCI what to do when the rule is triggered.

1. Under Actions:

o Action Type: Notifications.

o Compartment: Select the compartment where your Topic exists.

o Topic: Select the topic you created earlier.

2. Click Create Rule.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 3 38 28 PM" src="https://github.com/user-attachments/assets/ead6c53c-3e55-4f08-aff2-7877eaeb0388" />

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 3 46 23 PM" src="https://github.com/user-attachments/assets/126974ee-8568-4bac-9d62-5a908fe0f85b" />




