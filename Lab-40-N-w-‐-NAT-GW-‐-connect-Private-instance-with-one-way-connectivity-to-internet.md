# N/w - NAT GW - connect Private instance with one way connectivity to internet

**Objective:**

Establish one-way internet connectivity from the private instance.

(A) Log in to a private instance in the Spoke Virtual Cloud Network (VCN) using the Bastion server.

(B) Configure the NAT Gateway to enable instances in the private subnet to access the internet while blocking any inbound internet traffic.

# 1. Access the Application server

Connect to the Application server via the Bastion Server.
```
ssh -i /home/opc/keys/privkey.pem opc@192.168.0.142
```

<img width="1440" height="900" alt="Screenshot 2026-09-24 at 11 27 50 AM" src="https://github.com/user-attachments/assets/8d57d0c2-ed81-4892-ae1b-68065f2477f3" />

# 2. Ping google.com

Once connected to the Application server, attempt to ping google.com.Observe that the ping request is successful.






