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

