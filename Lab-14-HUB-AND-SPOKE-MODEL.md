# HUB AND SPOKE MODEL

# 1. Introduction

The Hub-and-Spoke model is a network architecture used to connect multiple Virtual Cloud Networks (VCNs) in a centralized and controlled manner.

In Oracle Cloud Infrastructure (OCI):

* The Hub VCN acts as the central networking point.
* Spoke VCNs contain application workloads.
* The Dynamic Routing Gateway (DRG) provides connectivity between the Hub and Spoke VCNs.
* Route Tables determine where network traffic is sent.
* Security Lists or Network Security Groups (NSGs) control allowed traffic.

# 2. What is a Hub-and-Spoke Model?

The Hub-and-Spoke model consists of:

Hub

The Hub VCN is the central VCN through which network connectivity can be managed.

The Hub can contain:

Bastion/Jump Server
Network Virtual Appliance (NVA)
Firewall
Shared services
Internet connectivity
DNS services
Centralized inspection services
Spokes

The Spoke VCNs are workload VCNs connected to the Hub.

For example:

Hub VCN
   |
   +---- Spoke VCN 1 → Application
   |
   +---- Spoke VCN 2 → Database
   |
   +---- Spoke VCN 3 → Development
   |
   +---- Spoke VCN 4 → Production

This allows different applications or environments to remain isolated while still using centralized networking services.

# 3. Why Use Hub and Spoke?

The architecture provides centralized network management.

The architecture provides centralized network management.

* Main advantages
* Centralized connectivity
* Network segmentation
* Security control
* Simplified management
* Reduced duplicate network components
* Controlled communication between VCNs
* Centralized inspection and firewalling
* Scalability

Instead of creating direct connectivity between every VCN, the VCNs can connect through the central Hub.

# 4. Hub VCN

The Hub VCN is the central component.

A typical Hub VCN may contain:

                 HUB VCN
                    |
        +-----------+-----------+
        |                       |
   Public Subnet           Private Subnet
        |                       |
   Bastion/Jump              NVA/Firewall
      Server                     |
        |                        |
        +-----------+------------+
                    |
                   DRG

The Hub may provide:

* Administrative access
* Internet access
* Security inspection
* Shared services
* Routing between Spokes
* Connectivity to on-premises networks

# 5.Spoke VCN

A Spoke VCN normally contains application workloads.

Example:

              SPOKE VCN
                  |
       +----------+----------+
       |                     |
 Public Subnet         Private Subnet
       |                     |
 Load Balancer        Application Server
                             |
                         Database

Spokes can be separated according to:

* Application
* Environment
* Business unit
* Development/Testing/Production
* Security requirements

# 6. Dynamic Routing Gateway (DRG)

The DRG is an important component in OCI Hub-and-Spoke architecture.

It provides routing connectivity between:

VCNs
On-premises networks
Other supported networks

Conceptually:

             HUB VCN
                 |
                 |
                DRG
          _______|_______
         |       |       |
         |       |       |
      Spoke 1 Spoke 2 Spoke 3

The DRG uses DRG route tables and attachments to determine how traffic is forwarded.

# 7.VCN Route Tables

A route table contains routing rules.

A route rule consists of:

Destination CIDR
       +
Next Hop

Example:

Destination CIDR: 10.20.0.0/16
Target: DRG

This means traffic destined for 10.20.0.0/16 should be sent to the DRG.

Example

Suppose:

Hub VCN       = 10.0.0.0/16
Spoke 1 VCN   = 10.1.0.0/16
Spoke 2 VCN   = 10.2.0.0/16

A route table in the Hub might contain:

Destination       Target
--------------------------------
10.1.0.0/16       DRG
10.2.0.0/16       DRG
0.0.0.0/0         Internet Gateway

# 8.Security Lists

Security Lists control traffic at the subnet level.

Example:

Ingress:
Source: 10.1.0.0/16
Protocol: TCP
Destination Port: 22
Action: Allow

This allows SSH traffic from the specified network.

For example, if a private Spoke instance should accept SSH only from a Bastion subnet, the security rules should allow TCP port 22 only from the required source CIDR.

# 10.Internet Gateway

Security Lists control traffic at the subnet level.

Example:

Ingress:
Source: 10.1.0.0/16
Protocol: TCP
Destination Port: 22
Action: Allow

This allows SSH traffic from the specified network.

For example, if a private Spoke instance should accept SSH only from a Bastion subnet, the security rules should allow TCP port 22 only from the required source CIDR.












