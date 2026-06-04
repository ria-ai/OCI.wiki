# Oracle Cloud IAM: Users & Groups

A User is an individual account that can sign in to Oracle Cloud.
A Group is a collection of users that share the same permissions.
## Example
```
Users:
- Ria
- Amit
- Priya

Group:
Developers
   ├─ Ria
   ├─ Amit
   └─ Priya
```
Policy:
```
Allow group Developers to manage instances in compartment Dev
```
Result:

Ria, Amit, and Priya all get the same permissions through the Developers group.

# Navigation in OCI Console
1. sign in to Oracle Cloud.

<img width="1440" height="900" alt="Screenshot 2026-06-04 at 10 41 55 AM" src="https://github.com/user-attachments/assets/17c2d2d4-0ea7-4ccb-b808-61790253d678" />

2.Open Identity & Security.

<img width="1440" height="900" alt="Screenshot 2026-06-04 at 11 07 27 AM" src="https://github.com/user-attachments/assets/dd6bfbdc-dfc0-41e2-acca-a89999736ffc" />

3.Select Domains (or IAM, depending on your tenancy setup).

4.Open:
Users to manage users
Groups to manage groups

5.Add users to groups and assign policies.
