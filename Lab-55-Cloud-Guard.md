# Cloud Guard

Lab Objective

Configure OCI Cloud Guard for Security Posture Management, create a monitored target, review detector rules, identify a security problem, and process the problem using an appropriate remediation action. What is OCI Cloud Guard? OCI Cloud Guard is a cloud-native security service that continuously monitors OCI resources and activities to identify security weaknesses, misconfigurations, and potentially risky activity. It provides a centralized view of the security posture of OCI resources and can recommend or automate corrective actions.

What is Security Posture Management? Security Posture Management focuses on continuously checking the cloud environment against security best practices and identifying configurations that could introduce risk.

For example:

Publicly accessible resource Weak IAM configuration Missing MFA Insecure network configuration Risky user activity Cloud Guard can detect these conditions and generate security problems.

Important Cloud Guard Components

1. Target
A Target defines the scope of resources that Cloud Guard monitors.

For example:
```
Root Compartment
      |
      +-- Production
      |
      +-- Development
      |
      +-- Security
```
You can configure Cloud Guard to monitor the root compartment and its child compartments or a more limited scope.

2. Detector Recipe
A detector recipe contains rules that Cloud Guard uses to identify security problems.

There are Oracle-managed and user-managed recipes.

Examples include rules for:

Public resources IAM/MFA issues Network configuration Object Storage exposure Suspicious activity 3. Problem

When a detector identifies a security issue, Cloud Guard creates a Problem.

Example:
```
Detector Rule
     ↓
Public Object Storage Bucket detected
     ↓
Cloud Guard Problem
     ↓
Risk information + affected resource
```
4. Responder Recipe

A responder defines what action Cloud Guard can take when a problem is detected.

Responses can include:

Notification Corrective/remediation action Automatic response User-confirmed response Oracle notes that responder activity is logged as OCI Audit events.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 50 43 PM" src="https://github.com/user-attachments/assets/3be99d73-1ec8-47a0-a2fd-878677486332" />

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 51 55 PM" src="https://github.com/user-attachments/assets/c5210d42-cfa2-4a93-87c5-b6a364978f18" />

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 53 48 PM" src="https://github.com/user-attachments/assets/2b77f95f-4758-474b-b4a4-cce998a06ab6" />

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 5 53 48 PM" src="https://github.com/user-attachments/assets/c82b4df0-0f38-497c-bfdf-db6e1ebb248a" />






