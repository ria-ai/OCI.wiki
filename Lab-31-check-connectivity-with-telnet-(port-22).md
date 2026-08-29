# check connectivity with telnet (port 22)

# Overview


Telnet can be used to test whether a TCP connection can be established to a specific host and port.

For SSH connectivity troubleshooting, TCP port 22 is the standard port used by the SSH service.

In this example, we verify connectivity from an OCI Bastion Server to a private OCI Compute Instance.

# Prerequisites

* OCI Bastion Server

* Private OCI Compute Instance

* SSH service running on the private instance

* Network Security List/NSG allowing TCP port 22

* Access to the Bastion Server

* Telnet installed on the Bastion Server


# Step 1: Connect to the Bastion Server

From the Mac Terminal:
```
ssh -i ~/Desktop/Keys/<private-key> opc@<bastion-public-ip>
```
After successful login:
```
[opc@bastion-server ~]$
```

<img width="1440" height="900" alt="Screenshot 2026-08-29 at 10 15 28 AM" src="https://github.com/user-attachments/assets/dc054349-fe26-4956-93b2-81a529551ca1" />


# Step 2: Check Basic Network Connectivity

Use ping to verify that the Bastion Server can reach the private instance.
```
ping 10.0.1.92
```
Example successful result:

<img width="1440" height="900" alt="Screenshot 2026-08-29 at 10 18 01 AM" src="https://github.com/user-attachments/assets/354ebe9e-fa8c-4977-bbc8-da713c2baa1a" />

If the result shows 0% packet loss, the Bastion Server can reach the private instance using ICMP.


# Step 3: Install Telnet

Check whether Telnet is installed:
```
telnet
```
If you receive:
```
telnet: command not found
```
install Telnet:
```
sudo dnf install -y telnet
```
<img width="1440" height="900" alt="Screenshot 2026-08-29 at 10 22 35 AM" src="https://github.com/user-attachments/assets/d34abd2e-c3ea-4e7f-84c9-06b601329b48" />

# Step 4: Test TCP Port 22

Run:
```
telnet 10.0.1.92 22
```
A successful connection looks like:

<img width="1440" height="900" alt="Screenshot 2026-08-29 at 10 26 06 AM" src="https://github.com/user-attachments/assets/bc7ab1ec-5adc-4cda-8512-72bf8f9a69d5" />


This confirms that TCP port 22 is reachable and an SSH service is listening.













