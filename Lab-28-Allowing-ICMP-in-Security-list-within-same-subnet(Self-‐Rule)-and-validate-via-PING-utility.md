Open 1st instance in a putty and run below command to know host's IP
```
hostname -i
```
<img width="1440" height="900" alt="Screenshot 2026-08-14 at 9 32 19 AM" src="https://github.com/user-attachments/assets/be42728c-83fc-4f4a-baa6-05125fd3dd46" />

Next open 2nd instance in a putty and run below command to know host's IP
```
hostname -i
```
<img width="1440" height="900" alt="Screenshot 2026-08-14 at 9 35 11 AM" src="https://github.com/user-attachments/assets/ce5cca1b-3c15-41ad-88c4-2510d5c9410d" />

Now, Try to ping one instance to another instance in same subnet
```
ping (host IP)
```
As we can see in below screen ,we are not able to connect/ping to one instance to another.

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 10 46 53 PM" src="https://github.com/user-attachments/assets/5062d668-0b13-4c89-b972-b0033e1e604f" />

Go to console, click on burger menu and select VCN in Networking section

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 9 46 39 AM" src="https://github.com/user-attachments/assets/1087b8f6-4db4-44a2-9be8-f646e2eaeb29" />

Scroll down and open the subnet (In which both instance are created)

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 9 48 36 AM" src="https://github.com/user-attachments/assets/5863345d-7c9d-42b9-9933-611795c6eef8" />

Again scroll down and click on security list under Resources and open Default security list

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 10 49 43 PM" src="https://github.com/user-attachments/assets/7e9ac9d3-141b-45aa-bac9-d331cb577623" />

Open your Public/private subnet and copy IPv4 CIDR

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 9 55 29 AM" src="https://github.com/user-attachments/assets/1fdf98cb-a873-40f6-a9ea-007822ee2afb" />


Again open security list and click on add Ingress rule under Ingress rule

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 9 56 44 AM" src="https://github.com/user-attachments/assets/643dff09-4147-4587-8572-6bc15090f7a1" />

New rule is created.as this rule allowed to connect 2 instance in the same subnet.

<img width="1440" height="900" alt="Screenshot 2026-08-14 at 10 02 41 AM" src="https://github.com/user-attachments/assets/c50e86f7-2cec-4a94-b988-9cb44c75dccf" />

As we can see here, we are now able to connect/ping between 2 instances in same subnet





