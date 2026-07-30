# Tags
What are Tags in OCI?
In Oracle Oracle Cloud Infrastructure, Tags are metadata labels that you attach to OCI resources to organize, manage, track, automate, and control cloud resources.

A tag works like a label or identifier added to resources such as:

• Compute Instances

• Block Volumes

• Object Storage Buckets

• VCNs

• Load Balancers

• Databases

• Kubernetes Clusters

• Compartments

# Why Tags are Important
In real-time cloud environments, companies may have:

• Hundreds of servers

• Multiple teams

• Multiple environments

• Multiple projects

Without tags, it becomes difficult to:

• Identify resources

• Track costs

• Apply governance

• Automate operations

Tags solve this problem.
Without tags:

• Difficult to know which resource belongs to whom.

With tags:

• Every resource can have labels like:

o Department=DevOps

o Environment=Production

o Project=BankingApp

Now OCI can easily:

• Filter resources

• Generate cost reports

• Apply policies

• Automate tasks

# OCI Tag Architecture Flow
```
User Creates Resource

        |
        v
Apply Tags
        |
        v
OCI Stores Metadata
        |
        +------------------+
        |                  |
        v                  v
Cost Tracking         Resource Search
        |
        v
IAM Policies / Automation
```
# Types of Tags in OCI
OCI provides mainly 2 types of tags:
# 1. Free-form Tags
Free-form tags are simple:

Key : Value

No namespace required.

Example

Project : BankingApp

Owner : Ria

Environment : Mukherjee
Use Case

Small startup company:

• Few resources

• Small team

• No strict governance

They simply add:

Team : Testing

Advantages

• Very easy

• Quick implementation

• No setup needed

Disadvantages

• Typing mistakes possible

• No standardization

• Duplicate tags possible

Example:

Env : Prod

Environment : Production

environment : production

All are treated differently.

# 2. Defined Tags
Defined tags are:

• Pre-created

• Structured

• Controlled

• Governed by administrators

They use:

Namespace.Key = Value

Defined Tag Architecture

Structure:

Tag Namespace → Tag Key → Tag Value

Example:

Operations.Environment = Production

Components of Defined Tags

A) Tag Namespace

Namespace is a container for tag keys. It groups related tags together.
Purpose

Namespaces help:

• Organize tags

• Avoid conflicts

• Improve governance

Example Without Namespace

Environment=Prod

Another team may create:

Environment=Production

Confusion occurs.

Example With Namespace

DevOps.Environment=Prod

Finance.Environment=Budgeting

Now everything is organized.
B) Tag Key

The actual attribute name.

Example

Inside DevOps namespace:

Environment

Project

Owner

C) Tag Value

Actual assigned value.

Example

Environment = Production
Cost Tracking Using Tags

One of the biggest uses of tags.

Example

Company wants monthly billing by department.

Tags:

Finance.Department=Finance

DevOps.Department=IT

# Steps to Create Tag
# PART 1 — Create Tag Namespace
# Step 1:
Go to:

Menu → Governance & Administration → Tenancy Management → Tag Namespaces
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 01 56 PM" src="https://github.com/user-attachments/assets/b8d2fe59-0816-451a-a0ff-6ca2d3169b3c" />

# Step 2:
Click Create Namespace
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 03 23 PM" src="https://github.com/user-attachments/assets/c041fa36-fa8b-4208-bb10-ed88155ab0b2" />

# Step 3:
Enter Details

Select compartment

Namespace name

Description

Click create
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 10 14 PM" src="https://github.com/user-attachments/assets/fdc0803e-3f63-47aa-82f9-77bf10645837" />

# PART 2 — Create Tag Key Definition
# Step 1:
Open Namespace
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 11 15 PM" src="https://github.com/user-attachments/assets/2edee73a-5a15-4e01-a01b-28e4c42a4c9f" />

# Step 2:
Click Create Tag Key Definition
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 14 30 PM" src="https://github.com/user-attachments/assets/4546e145-c032-4509-9c3f-4e23e8a662f0" />

# Step 3:
Enter Tag Key Details

Name:

Description:

Always turn on Cost tracking: Cost-tracking tags are passed to the billing system to allow you to filter your bill and view usage by tag.

Tag value

• Static Value: A tag value type where the user manually types in a custom string to set the value for the tag key.

• A List of Values: A tag value type where the user must select from a predefined drop-down list of specific options (such as prod, uat, test, or dev) to set the value for the tag key.

Click Create
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 18 59 PM" src="https://github.com/user-attachments/assets/c2458523-bb3b-4129-974e-ccc460bb824d" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 20 34 PM" src="https://github.com/user-attachments/assets/b5244d33-bcf3-4a93-adce-e72b47c307dc" />

# PART 3 — Apply Defined Tags to Resource
# Step1:
Open Resource

Compute → Instances

Open instance.

Click Tags
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 23 20 PM" src="https://github.com/user-attachments/assets/933b6eae-2e63-47bd-9b83-abad0a70a71b" />

# Step 2:
Under Tags

Click add
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 25 23 PM" src="https://github.com/user-attachments/assets/b8c99837-1118-4846-9de7-f24cef83bdcc" />

# Step3:
Add Defined Tag

Select Namespace

Select Key

Select Value

Click Add Tag
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 27 09 PM" src="https://github.com/user-attachments/assets/e4ff1f25-51b5-4bcd-a85f-85b08db88189" />
<img width="1440" height="900" alt="Screenshot 2026-07-30 at 9 28 09 PM" src="https://github.com/user-attachments/assets/eb293f57-81f9-424c-82e1-387adfda78df" />









