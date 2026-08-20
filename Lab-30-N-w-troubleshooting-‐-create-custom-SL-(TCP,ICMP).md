# N/w troubleshooting - create custom SL (TCP,ICMP)

In Oracle Cloud Infrastructure, when a server is not reachable using ping, the issue is usually related to:

• ICMP traffic blocked

• Security rules missing

• Route issue

• OS firewall blocking traffic

Ping works using:

ICMP Protocol

So OCI must allow ICMP traffic at:

1.Security List / NSG level

2.Operating System level

# Why We Usually Avoid Default Security List

because:

• It is shared by multiple resources

• Changes affect all instances in subnet

• Less secure

• Difficult to manage in production

• Not following security best practices

# We create custom Security Lists for:

• Better security

• Separate rules for each application

• Easy troubleshooting

• Controlled access

• Production environment standards

Example:

• Web Server → Allow HTTP/HTTPS

• Bastion Server → Allow SSH only

• Database Server → Allow only DB ports

This follows:

Least Privilege Principle

Meaning:

Allow only required traffic

# Steps to Create Security List

# Step 1:

Go to VCN

Select VCN

Go to security

Click create Security List

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 4 04 28 PM" src="https://github.com/user-attachments/assets/c2aa51d0-0d61-4a7e-b52b-4c8ee768ee50" />

# Step 2:

Under create security list

Give name

Select compartment

Click create

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 00 40 PM" src="https://github.com/user-attachments/assets/ff2226fe-dd99-4ae2-9fbf-063885ecdb25" />

# Step 3:

Attach security list to public subnet

Go to subnet

Select public subnet

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 04 28 PM" src="https://github.com/user-attachments/assets/48dc1a8c-d594-462d-a1e1-a6ca2c809fd8" />

# Step 4:

Inside public subnet

Go to security

Click on Add security list

Choose security list compartment and security list

Click add

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 07 31 PM" src="https://github.com/user-attachments/assets/d157be99-e714-448f-a77d-1f508c041b25" />

We have to remove default security list.Because the public subnet will be confused between two security list, which one to use?

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 09 10 PM" src="https://github.com/user-attachments/assets/f9c820b9-5ca2-48af-81cc-afb6fff6e989" />

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 21 16 PM" src="https://github.com/user-attachments/assets/2ec8e426-abd1-4e07-833e-5d3b623533b0" />

After removing the default rule, we lost SSH connection.

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 28 11 PM" src="https://github.com/user-attachments/assets/6026f05d-c26d-4d1d-9d7a-921fd8105e17" />

To establish the ssh connection we have to add the rule in security list

Go to security list

Click on add ingress rule

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 31 42 PM" src="https://github.com/user-attachments/assets/63f05a27-780e-41e9-bedc-b243b1c7fe64" />

Under Add Ingress Rule

Give Source CIDR

IP Protocol

Destination Port

Click add ingress rule

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 42 10 PM" src="https://github.com/user-attachments/assets/6988f43d-7881-4eb9-ad92-93089b0808ac" />

Our SSH connection establish successfully

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 43 51 PM" src="https://github.com/user-attachments/assets/8c7244f3-c1f4-4b3b-9666-cc7f29d7d8a0" />

# Troubleshooting ping server

Here our ping is not working

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 47 11 PM" src="https://github.com/user-attachments/assets/60a23799-36e8-459c-9c10-71aefb431c8e" />

# Steps:

Add egress rule in security list

Go to security list

Click on Add egress rule

Give destination CIDR

IP Protocol

Click add egress rule

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 50 10 PM" src="https://github.com/user-attachments/assets/4fba1e1e-a6df-4203-9027-5373e260cbe6" />

Ping is working now

<img width="1440" height="900" alt="Screenshot 2026-08-20 at 5 51 34 PM" src="https://github.com/user-attachments/assets/9fe78e00-7701-4bc4-b4a7-96510468134e" />







