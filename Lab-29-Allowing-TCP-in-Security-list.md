# Allowing TCP in Security list 

# Steps

1.Go to ☰ Menu → Networking → Virtual Cloud Networks

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 02 06 PM" src="https://github.com/user-attachments/assets/3beda2b1-2474-41f0-aa0a-f1c827d2ef1a" />

2.Open your VCN.

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 03 49 PM" src="https://github.com/user-attachments/assets/dae775b4-4bcd-45e9-aa71-04740415e851" />

3.Click Security Lists.

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 05 46 PM" src="https://github.com/user-attachments/assets/00e8231b-793a-44c1-8ebf-af72e1fa8295" />

4.Open the Security List associated with your subnet.

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 08 09 PM" src="https://github.com/user-attachments/assets/adbe3b02-2332-47c9-91b3-a74f56334d4e" />

5.Under Ingress Rules, click Add Ingress Rules.

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 27 39 PM" src="https://github.com/user-attachments/assets/13ae4d7e-efa5-4b3f-9ca3-e0203bf31fb4" />

6.Now remove open to all TCP protocol from the security list.

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 32 42 PM" src="https://github.com/user-attachments/assets/36fd1ae8-d833-4f88-abc6-4f1f8dac45bd" />

7.Now we can log in from putty successfully .

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 8 34 37 PM" src="https://github.com/user-attachments/assets/32d05d78-b794-4e9c-9277-4c232ff37218" />

