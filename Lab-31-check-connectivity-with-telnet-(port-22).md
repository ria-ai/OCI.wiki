# check connectivity with telnet (port 22)

# Step by step guide

1. Test the correct public IP with nc
Run the netcat command using your actual target IP:
```
nc -zv 129.213.20.128 22
```

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 5 02 35 PM" src="https://github.com/user-attachments/assets/9927115f-8d69-4678-9a85-929b0a002dcc" />

2. Open Port 22 in Oracle Cloud Console (Security List)

Log in to the Oracle Cloud Console

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 4 51 39 PM" src="https://github.com/user-attachments/assets/dca547be-4f0a-4986-a000-b676c3ee2d7f" />

Go to Networking > Virtual Cloud Networks (VCN).

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 4 53 42 PM" src="https://github.com/user-attachments/assets/75e2d13e-a4d0-42e0-8855-9d9486f6ae21" />

Click your VCN, then select the Security List associated with your instance's public subnet.

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 4 58 47 PM" src="https://github.com/user-attachments/assets/1adcca8b-139d-442f-9ca8-79fe4d4d22c7" />

Under Ingress Rules, click Add Ingress Rules:

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 5 04 53 PM" src="https://github.com/user-attachments/assets/cbd5d554-9632-4b02-91a8-e2b913ad405b" />


Once configured, re-run nc -zv 129.213.20.128 22 to confirm succeeded!, then attempt your ssh connection.

<img width="1440" height="900" alt="Screenshot 2026-08-27 at 5 07 10 PM" src="https://github.com/user-attachments/assets/cda574e8-c658-43e0-8f2c-d4ac34735626" />


