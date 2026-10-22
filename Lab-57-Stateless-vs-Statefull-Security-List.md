# Stateless vs Statefull Security List

**Overview**

In Oracle Cloud Infrastructure (OCI), Security Lists control inbound (ingress) and outbound (egress) network traffic for resources in a subnet.

OCI supports two types of security rules:

Stateful: Automatically allows response traffic for an established connection.

Stateless: Requires explicit rules for both incoming and outgoing traffic.

**1. Stateful Security Rules**

Connection tracking is enabled.

Response traffic is automatically allowed.

Fewer security rules are generally required.

Suitable for most standard workloads.

Example: Allow inbound HTTP traffic on TCP port 80. The server's response is automatically allowed.

**2. Stateless Security Rules**

Connection tracking is disabled for matching traffic.

Explicit rules are required for request and response traffic.

More careful configuration is necessary.

Can be useful for certain high-volume workloads.

Example: Allow inbound TCP traffic on port 80 and configure an appropriate outbound rule for the response traffic.

**Conclusion**

Stateful rules automatically allow matching response traffic, while stateless rules require explicit permission in both directions. Choose the rule type based on your application's security and networking requirements.



