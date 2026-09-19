# N/W Troubleshooting - Step by Step how to troubleshoot user complaining Application is down.(hint - netstat,firewall,port)

# Scenario

• Server A and Server B are in the same subnet.

• Ping is working between servers.

• OCI Security List / NSG rules are already configured correctly.

• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).

• Issue may be due to Linux Firewall (firewalld) on the target server.

# Troubleshooting Steps

# 1. Verify Basic Connectivity

**From Source Server:**
```
ping <target_server_ip>
```
```
ping 192.168.0.142
```

If ping works, network connectivity is fine. Our ping works fine.

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 09 06 AM" src="https://github.com/user-attachments/assets/00685731-d4f0-40fa-9608-d87bd20dfaed" />

# 2. Check Port Connectivity

**From Source Server:**
```
telnet <target_server_ip> <Port_Number>
```
```
telnet 192.168.0.142 80
```
  
<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 15 06 AM" src="https://github.com/user-attachments/assets/479eaf14-66cf-48ca-9fc8-209439a7e0e0" />

Our connection fails, so we have to continue troubleshooting.

# 3. Verify OCI Network Configuration

**Security List Ingress Rule**

**Here we have the ingress rule**

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 20 54 AM" src="https://github.com/user-attachments/assets/27c3bd3b-c344-4552-b35f-9f606a5b4876" />

# 4. Check firewalld Status

**On Target Server:**
```
systemctl status firewalld
```
**Output:**
running

If firewalld is running, check firewall rules. Our firewall is active(running).

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 24 43 AM" src="https://github.com/user-attachments/assets/7ed89d97-e43e-4209-b4dd-6f990709e614" />

**Check Allowed Ports**

```
sudo firewall-cmd --list-ports
```
**Expected Output:**

80/tcp

If our port is not listed, firewall is blocking it or port is not added in firewall

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 36 02 AM" src="https://github.com/user-attachments/assets/a1b59a88-a54d-4e74-872c-0df5145c0f2c" />

**Add Required Port**

**Example for port 80:**

```
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
```

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 38 37 AM" src="https://github.com/user-attachments/assets/512683a8-9f8b-4244-af71-1f64b7f788f2" />

**Reload firewall:**

```
sudo firewall-cmd --reload
```

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 41 21 AM" src="https://github.com/user-attachments/assets/46b8f2d2-cb68-419e-81f6-0218d15e992a" />

**Verify:**

```
sudo firewall-cmd --list-ports
```
**Expected:**

80/tcp

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 44 02 AM" src="https://github.com/user-attachments/assets/f04ba20e-be05-4a26-9186-5e6a01793371" />

# 5. Test Again

**From Target Server:**
```
telnet <Server_IP> <Port_Number>
```
```
telnet 192.168.0.142 80
```
**Expected:**
Connected to <Server_IP>

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 52 26 AM" src="https://github.com/user-attachments/assets/326ed105-e8bd-43f2-a544-6c42de3a9dd5" />

But still we get connection refused error.

# 6. Verify Service is Listening on Port 80

```
netstat -tulnp | grep 80
```
**Expected Output**

tcp LISTEN 0 128 *:80 :

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 11 57 14 AM" src="https://github.com/user-attachments/assets/1f98d0d7-4ba6-4454-abd7-6317724987fa" />

No output is displayed. So no application/service is listening on Port 80.

# 7. Verify httpd Service Status

Check whether httpd service is running:
```
systemctl status httpd
```
<img width="1440" height="900" alt="Screenshot 2026-09-17 at 12 01 32 PM" src="https://github.com/user-attachments/assets/fb346a5a-f337-4448-b269-08349d3b36d1" />

Port 80 was allowed in OCI Security Lists and Linux firewalld. However, no application or service was listening on Port 80 on the target server. Therefore, connection attempts were rejected with "Connection Refused".

Why "Connection Refused"?

• Connection Timed Out → Network/Firewall issue

• Connection Refused → Server reachable, but no service listening on that port

# 8. Install Apache HTTP service

**Install the Apache package:**
```
dnf install httpd -y
```
<img width="1440" height="900" alt="Screenshot 2026-09-17 at 12 05 43 PM" src="https://github.com/user-attachments/assets/bf010193-8dcf-447c-b737-e350526e3e80" />

Apache HTTP Service was installed successfully.

**Start and Enable Apache Service**
```
systemctl start httpd
```
**Enable the service to start automatically after reboot:**

```
systemctl enable httpd
```
**Verify service status:**
```
systemctl status httpd
```
**Expected Output**
active (running)

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 12 12 45 PM" src="https://github.com/user-attachments/assets/f508bb00-1e5d-46c7-ad31-0c5fd4d287f5" />

Apache service is running successfully.

# 9. Verify Port 80 is Listening

```
netstat -tulnp | grep 80
```
<img width="1440" height="900" alt="Screenshot 2026-09-17 at 12 16 27 PM" src="https://github.com/user-attachments/assets/23da4204-41df-4016-b1b3-3c2abe5983fa" />
The server is now listening on Port 80.

# 10. Verify port connectivity on source Server

```
telnet 192.168.0.142 80
```

<img width="1440" height="900" alt="Screenshot 2026-09-19 at 9 20 59 PM" src="https://github.com/user-attachments/assets/de6bd410-203b-4c95-866b-4dc05728d12f" />

The web service is responding successfully on Port 80.


# Troubleshooting Summary

The issue was related to port 80 connectivity between two servers in the same subnet. Initial troubleshooting confirmed that basic network connectivity was working successfully, as the target server responded to ping requests. Port connectivity testing using telnet failed, indicating that further investigation was required.

OCI Security List configuration was verified, and the required ingress rule for TCP port 80 was already present. The Linux firewall (firewalld) was checked and found to be active. Port 80 was verified in the firewall configuration and was successfully allowed.

Despite the firewall configuration being correct, telnet continued to return a "Connection Refused" error. This indicated that the target server was reachable, but no service was listening on port 80. Verification using netstat confirmed that no process was listening on the required port.

Further investigation revealed that the Apache HTTP Server (httpd) package was not installed on the target server. The Apache HTTP Server was installed, started, and enabled. After installation, port 80 was verified to be in a listening state. A final telnet test from the source server confirmed successful connectivity to port 80.

**Root Cause**

No application/service was listening on port 80 because the Apache HTTP Server (httpd) was not installed on the target server.

**Resolution**

Installed and started the Apache HTTP Server (httpd), verified port 80 was listening, and successfully restored connectivity between the servers.


 



