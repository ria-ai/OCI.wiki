# Step-by-Step Guide: Building a Scalable 3-Tier Application with a Load Balancer

# Step 1 — Connect to the Server

Connect to the server using SSH.

# Step 2 — Install Apache Web Server
```
sudo dnf install httpd -y
```
<img width="1440" height="900" alt="Screenshot 2026-10-15 at 5 13 59 PM" src="https://github.com/user-attachments/assets/08bc73a3-c1ce-44d4-b6d4-c9bb48cc7384" />

# Step 3 — Start and Enable Apache
```
systemctl start httpd

systemctl enable httpd
```
**Verify:**
```
systemctl status httpd
```
The status should show:

**Active:** active (running)

<img width="1440" height="900" alt="Screenshot 2026-10-15 at 5 21 04 PM" src="https://github.com/user-attachments/assets/67cafc4e-2dcd-4c91-bef1-0ce5e0c64adb" />

# Step 4 — Create the Website
```
 cd /var/www/html
```
```
 vi index.html
```
**Add:**

:wq! → Save and exit.

# Step 5 — Allow HTTP Port 80 in OS Firewall

**Start firewall service**
```
sudo systemctl start firewalld
```
**Then add port 80:**
```
sudo firewall-cmd --permanent --add-port=80/tcp
```
or
```
sudo firewall-cmd --permanent --add-service=http
```
```
sudo firewall-cmd --reload
```
**Verify:**
```
sudo firewall-cmd --list-ports
```
```
sudo firewall-cmd --list-services
```
<img width="1440" height="900" alt="Screenshot 2026-10-15 at 5 53 54 PM" src="https://github.com/user-attachments/assets/cf8a4efb-c23b-4cde-9197-00befe01e668" />

# Step 6 — Verify Port 80
```
ss -lntp | grep :80
```
Port 80 should be in the **LISTEN **state.

<img width="1440" height="900" alt="Screenshot 2026-10-15 at 5 59 23 PM" src="https://github.com/user-attachments/assets/ff916fc4-b46d-4389-9da8-ddd956f0755c" />

# Step 7 — Verify the Website Locally
```
curl http://localhost
```
Expected output:

Website content

This confirms that the **web server and website are working locally.**

<img width="1440" height="900" alt="Screenshot 2026-10-15 at 7 29 13 PM" src="https://github.com/user-attachments/assets/dbaaf751-cf49-413e-8fa8-b6b8b19fd794" />

# Step 8: Configure Security List

Add an inbound rule to the **Security List associated with the Bastion Server's subnet:**


Source | Protocol | Destination Port | Description
-- | -- | -- | --
0.0.0.0/0 | TCP | 80 | Allow HTTP traffic from the Internet

<img width="1440" height="900" alt="Screenshot 2026-10-15 at 6 05 52 PM" src="https://github.com/user-attachments/assets/6ab0f0ad-da93-4b23-b180-2936e3025d73" />


# Step 9: Verify Route Table

Ensure that the Route Table associated with the Bastion Server's subnet has a default route to the Internet Gateway:


Destination | Target Type | Target
-- | -- | --
0.0.0.0/0 | Internet Gateway |  

<img width="1440" height="900" alt="Screenshot 2026-10-15 at 6 08 50 PM" src="https://github.com/user-attachments/assets/bb2dafa5-3711-4ed8-b162-341bc073c9ec" />


# Step 10: Final Website Verification

Open a web browser and enter the Bastion Server's Public IP:
```
http://<bastion-public-ip>
```
<img width="1440" height="900" alt="Screenshot 2026-10-15 at 7 37 10 PM" src="https://github.com/user-attachments/assets/8eef83e8-9748-4671-93c5-0727d6bc002b" />


# Phase 2: Step-by-step guide to Host Application in Private Server

# Server Setup

# Step 1 — Connect to the Server

Connect to the server using SSH/Bastion.

# Step 2 — Install Apache Web Server
```
sudo dnf install httpd -y
```
# Step 3 — Start and Enable Apache
```
systemctl start httpd

systemctl enable httpd
```
**Verify:**
```
systemctl status httpd
```
<img width="1440" height="900" alt="Screenshot 2026-10-15 at 8 50 13 PM" src="https://github.com/user-attachments/assets/53325d9c-387d-4623-bfa8-c72863304705" />

Step 4 — Create the Website
```
cd /var/www/html
```
```
vi index.html
```
**Add:**
:wq! → Save and exit.

# Step 5 — Allow HTTP Port 80 in OS Firewall

# Start firewall service
```
systemctl start firewalld
```
Then add port 80
```
firewall-cmd --permanent --add-port=80/tcp
```
or
```
firewall-cmd --permanent --add-service=http
```
```
firewall-cmd --reload
```
**Verify:**
```
 firewall-cmd --list-ports/services
```
<img width="1440" height="900" alt="Screenshot 2026-10-15 at 9 40 07 PM" src="https://github.com/user-attachments/assets/d5a662ad-54fe-41c2-8de2-339fa8280320" />

# Step 6 — Verify Port 80
```
ss -lntp | grep :80
```
Port 80 should be in the **LISTEN state.**

# Step 7 — Verify the Website Locally
```
curl http://localhost
```
Expected output:

Website content

This confirms that the **web server and website are working locally.**

<img width="1440" height="900" alt="Screenshot 2026-10-16 at 12 27 12 AM" src="https://github.com/user-attachments/assets/1786ebce-48c3-4368-8ae0-ca501e932aaf" />

**Note:** We are currently configuring only one server. Repeat the same steps on the second server as well to ensure that both servers have the same web server, website configuration, port 80, and OS firewall settings

# Load Balancer Setup

# Step 1: Add Details

Go to: OCI Console → Networking → Load Balancers → Create Load Balancer

Configure the following:

**1.Load Balancer Name:**

Enter a suitable name for the Load Balancer.
**2.Visibility Type:**

Select Public.
**3.Assign a Public IP Address:**

Select Ephemeral or Reserved, based on the requirement.

For a fixed public IP, select Reserved

**4.Choose Networking:**

Select the appropriate Compartment.

Select the required VCN.

Select the Web Subnet where the Load Balancer will be deployed.

**5.Network Security Groups:**

Select the appropriate NSG if NSGs are being used.

Otherwise, leave this option unconfigured.

**6.Bandwidth:**

Select the required Minimum Bandwidth.

Select the required Maximum Bandwidth according to expected traffic.

**7.Security:**

Enable Web Application Firewall (WAF) if application-layer protection is required.

Otherwise, leave it disabled.

**8.Acceleration:**

Enable Acceleration if required for the application.

Click Next.

<img width="1440" height="900" alt="Screenshot 2026-10-16 at 12 44 26 AM" src="https://github.com/user-attachments/assets/5fdbbc1d-53c1-444b-a108-a2fe5cfa76e0" />

<img width="1440" height="900" alt="Screenshot 2026-10-16 at 12 46 19 AM" src="https://github.com/user-attachments/assets/a7bc66b6-07d0-48d1-ad3c-96b95a2896bc" />

# Step 2: Choose Backends

**Load Balancing Policy**

Select the appropriate policy based on the application requirement:

1. **Weighted Round Robin** — distributes traffic according to assigned weights.

2. **IP Hash** — directs requests from the same client to the same backend.

3. **Least Connections** — sends traffic to the backend with the fewest active connections.

For a standard web application, Weighted Round Robin can be selected.

**Select Backend Servers**

Select the **Backend Compartment**.

Select the required backend instances.



Add the required backend servers to the backend set.

Verify that the selected backend servers are added successfully.

Specify Health Check Policy

Configure the health check for the backend servers:

Protocol: Select TCP

Port: 80

Interval: Configure the required interval.

Timeout: Configure the required timeout.

Number of Retries: Configure the required retry count.

Backend Set

Enter a suitable Backend Set Name.
Max Connections

Enable and configure this option if the application requires a maximum connection limit. Otherwise, leave it disabled.
Security List

Select the appropriate option:

Manually configure security list rules,
or

Automatically add security list rules
For controlled environments, manually configuring the required rules provides better control.

Session Persistence

Select the appropriate option:

Disable session persistence when requests can be handled by any backend.

Enable cookie-based persistence when the application requires client sessions to remain on the same backend.

Click **Next.**

<img width="1440" height="900" alt="Screenshot 2026-10-16 at 12 51 20 AM" src="https://github.com/user-attachments/assets/8080df2b-cd48-43aa-a483-a4b77f1058d1" />

<img width="1440" height="900" alt="Screenshot 2026-10-16 at 12 51 47 AM" src="https://github.com/user-attachments/assets/705b6525-8145-4dc8-94d3-ed07cf069b00" />

# Step 3: Configure Listener

Configure the listener:

1.Listener Name

Enter a suitable listener name.
2.Traffic Type

Select HTTP.
3.Port

Enter 80.
SSL/TLS

If HTTPS is required:

Select HTTPS as the traffic type.

Configure the required SSL certificate and TLS settings.

If HTTP is being used:

Keep SSL/TLS configuration disabled.
Click Next.

# Step 5: Review and Create

Review the Load Balancer configuration, including:

Load Balancer details

Web Subnet

Backend Set and Backend Servers

Health Check

Listener

Logging configuration

If all configurations are correct, click Submit / Create Load Balancer.

# Step 6: Verify Load Balancer

After the Load Balancer is created:

1.Verify the Load Balancer status is Active.

2.Verify the assigned IP address.

3.Open Backend Sets.

4.Verify all required backend servers are listed.

5.Verify the backend port.

6.Check the health status of each backend.

7.Open Listeners and verify the listener status.

8.Verify the listener is listening on the expected port.

<img width="1440" height="900" alt="Screenshot 2026-10-16 at 2 01 35 AM" src="https://github.com/user-attachments/assets/a7721d1e-f179-42d2-abf7-9b3b15684edd" />

Note: The Load Balancer is currently showing a Critical backend health status. Therefore, the required network configuration, including Security Lists and Route Tables, must be completed to allow traffic between the Load Balancer and the backend servers.

# OCI Network Configuration

After creating the Load Balancer, configure the Security Lists and Route Tables associated with the Web, App, and DB subnets.

# Step 1: Configure Web Subnet

<img width="1440" height="900" alt="Screenshot 2026-10-17 at 12 25 14 PM" src="https://github.com/user-attachments/assets/44161e91-aeef-4609-95ea-57d5290b1200" />

<img width="1440" height="900" alt="Screenshot 2026-10-17 at 12 30 11 PM" src="https://github.com/user-attachments/assets/e556432b-575f-4c00-89f1-2ea7a3e802d9" />

# Step 2: Configure App Subnet

<img width="1440" height="900" alt="Screenshot 2026-10-17 at 12 32 14 PM" src="https://github.com/user-attachments/assets/50719f1c-fab1-4529-9105-88ad39dfb819" />

# Step 3: Configure DB Subnet

<img width="1440" height="900" alt="Screenshot 2026-10-17 at 12 33 48 PM" src="https://github.com/user-attachments/assets/cb3351ab-423a-47d6-baa4-6c23a5f7ee0f" />

# Verify Load Balancer Connectivity

After completing the Load Balancer and network configuration, verify that the application is accessible through the Load Balancer.

1.Open the Load Balancer in the OCI Console.

2.Copy the Public IP Address assigned to the Load Balancer.

3.Open a web browser and enter the Load Balancer Public IP using HTTP:
```
http://<Load-Balancer-Public-IP>
```
4.Verify that the application website is displayed successfully.

5.Refresh the page multiple times to verify that traffic is being distributed across the configured backend servers.

6.Confirm that the backend servers are showing Healthy status in the Load Balancer backend set.

Expected Result:

The application website should be accessible through the Load Balancer Public IP, confirming that the Load Balancer, networking, listener, and backend connectivity are working correctly.

<img width="1440" height="900" alt="Screenshot 2026-10-17 at 12 36 39 PM" src="https://github.com/user-attachments/assets/c6efd0c8-b52e-4d8e-b1b9-d62d65008ae9" />

<img width="1440" height="900" alt="Screenshot 2026-10-17 at 12 40 05 PM" src="https://github.com/user-attachments/assets/3c04094f-da09-4868-905e-64d8630c41e9" />








