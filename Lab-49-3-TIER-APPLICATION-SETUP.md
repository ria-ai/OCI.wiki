# 3-Tier Application Architecture

# Overview

This lab demonstrates the implementation of a 3-Tier Application Architecture.

The application infrastructure is divided into three separate tiers:

**Web Tie**r – Provides the public entry point through an OCI Load Balancer.

**Application Tier** – Hosts the application servers in a private subnet.

**Database Tier** – Hosts the database server in a separate private subnet.

Each tier is isolated using dedicated Subnets, Route Tables, and Security Lists.

The lab also demonstrates how to configure network routing, security rules, Load Balancer backend servers, health checks, and communication between the Application and Database tiers.

# Main OCI Components

* Virtual Cloud Network (VCN)

* Web Subnet

* Application Subnet

* Database Subnet

* Route Tables

* Security Lists

* Internet Gateway

* NAT Gateway

* Load Balancer

* Application Servers

* Database Server

# Architecture Overview

The application environment follows a layered architecture where each tier has a specific responsibility.

                         INTERNET
                            |
                            ↓
                  ┌──────────────────┐
                  │  Web Tier        │
                  │ Public Load      │
                  │ Balancer         │
                  └────────┬─────────┘
                           |
                           ↓
                  ┌──────────────────┐
                  │ Application Tier│
                  │ Private Subnet   │
                  │                  │
                  │ App Server 1     │
                  │ App Server 2     │
                  └────────┬─────────┘
                           |
                           ↓
                  ┌──────────────────┐
                  │ Database Tier   │
                  │ Private Subnet   │
                  │                  │
                  │ DB Server        │
                  └──────────────────┘


# Architecture Flow

The architecture follows a **Web → Application → Database** layered flow.

**Web Tier**

The Public Load Balancer acts as the entry point for users accessing the application.

It receives incoming HTTP requests from the Internet and forwards the requests to the backend application servers.

**Application Tier**

The Application Tier contains the backend application servers.

The servers are deployed in a private subnet and receive traffic from the Load Balancer.

Multiple application servers can be configured as backend servers to provide traffic distribution and availability.

**Database Tier**

The Database Tier contains the database server in a private subnet.

The database server accepts database connections from the Application Tier and is not directly exposed to the Internet.

# Traffic Flow

                         INTERNET
                            |
                            | HTTP :80
                            ↓
                  ┌──────────────────┐
                  │ Public Load      │
                  │ Balancer         │
                  └────────┬─────────┘
                           |
                           | HTTP :80
                           ↓
                 ┌─────────────────────┐
                 │ Application Tier    │
                 │                     │
                 │ App Server 1        │
                 │ App Server 2        │
                 └─────────┬───────────┘
                           |
                           | TCP :1521
                           ↓
                 ┌─────────────────────┐
                 │ Database Tier      │
                 │                     │
                 │ DB Server           │
                 └─────────────────────┘

# Create Subnets with Dedicated Route Tables and Security Lists

Create separate subnets for the Application Tier, Load Balancer Tier, and Database Tier, with a dedicated Route Table and Security List associated with each subnet.

app_subnet
 ├── app_subnet_rt
 └── app_subnet_sl

web_subnet
 ├── web_subnet_rt
 └── web_subnet_sl

db_subnet
 ├── db_subnet_rt
 └── db_subnet_sl

<img width="1440" height="900" alt="Screenshot 2026-10-09 at 7 30 07 PM" src="https://github.com/user-attachments/assets/1d32b4c5-2d61-45a2-838e-5fea282430e4" />


<img width="1440" height="900" alt="Screenshot 2026-10-09 at 7 31 03 PM" src="https://github.com/user-attachments/assets/bf68effc-75c2-41ec-b9ee-74044d3c2f2b" />

<img width="1440" height="900" alt="Screenshot 2026-10-09 at 7 32 25 PM" src="https://github.com/user-attachments/assets/986baf6c-67d2-4622-a11a-dbe656ecf3e6" />





