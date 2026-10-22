# Cloud Advisor

# 1. What is Cloud Advisor?

OCI Cloud Advisor is an OCI service that analyzes resources in an OCI tenancy and provides recommendations to improve cost, performance, and high availability.

It reviews resource usage and configuration and identifies opportunities for optimization.

# 2. Why do we use Cloud Advisor?

We use Cloud Advisor to:

* Reduce unnecessary cloud costs

* Improve resource performance

* Improve high availability

* Identify underutilized resources

* Optimize OCI resource utilization

# 3. How does Cloud Advisor analyze resources?

Cloud Advisor analyzes the configuration and usage of OCI resources and identifies optimization opportunities.

The general flow is:

Analyze Resources → Identify Opportunity → Generate Recommendation → Review → Implement → Verify

As an administrator, I first review the recommendation and affected resource before making any change.

# 4. What are the three main recommendation categories?

Cloud Advisor mainly provides recommendations in three categories:

**Cost Management**

Helps identify opportunities to reduce cloud costs.

**Performance**

Helps identify resources that can be optimized for better performance.

**High Availability**

Helps identify configuration changes that can improve fault tolerance and availability.

# 5. What are some examples of Cloud Advisor recommendations?

Examples include:

• Rightsize compute instances

• Delete unattached block volumes

• Enable performance auto-tuning for detached boot volumes

• Enable object lifecycle management

• Improve fault tolerance

• Enable monitoring on compute instances

The available recommendations depend on the resources and configuration in the tenancy.

# 6. What is the difference between Pending and Implemented status?

**Pending** means Cloud Advisor has identified a recommendation that has not yet been remediated.

**Implemented** means the recommended change has been applied and Cloud Advisor has recognized the remediation.

The status may not always change immediately after a manual change because Cloud Advisor may need to refresh its recommendation data.

# 7. What is Fix-it / Implement selected?

For supported recommendations, Cloud Advisor provides an Implement selected option.

I select the affected resource and click Implement selected.

This starts the Fix-it flow, where I can review and confirm the recommended change.

So, Fix-it is the implementation flow, while Implement selected is the Console option used to start that flow.

# 8. What is the difference between Fix-it and Manual implementation?

There are two ways to implement a recommendation:

**Fix-it implementation:**

Select Resource → Implement selected → Review → Confirm → Monitor → Verify

Cloud Advisor performs the supported configuration change.

**Manual implementation:**

If Implement selected is not available, I go to the respective OCI service and manually apply the recommended configuration.

After manual implementation, I verify the resource and Cloud Advisor status.

# 9. What is a Work Request?

A Work Request is used to track the progress of an asynchronous OCI operation.

After implementing a supported recommendation, I check the associated Work Request, if one is created.

Typical status flow:

Accepted → In Progress → Succeeded

If it fails, I check the Work Request error details to understand the reason.

# 10. How do you validate a recommendation after implementation?

After implementation, I perform three main checks:

Check the Work Request status, if applicable.

Verify the resource configuration from the respective OCI service.

Return to Cloud Advisor and check the recommendation status.

This confirms that the recommended configuration has actually been applied.

# 11. Practical Example – Detached Boot Volume Auto-Tune

In my OCI environment, Cloud Advisor generated the recommendation:

Enable performance auto-tuning for detached boot volumes

First, I opened the recommendation and reviewed the affected resources.

I selected:

amazon_app_server_backup (Boot Volume)

Before implementation, I verified:

• State: Available

• Detached volume auto-tune: Off

The Implement selected option was available.

I selected the boot volume and clicked Implement selected. This started the Fix-it flow.

I reviewed and confirmed the recommended change.

After the implementation, I went to the Boot Volume details and verified:

Detached volume auto-tune: On

Finally, I returned to Cloud Advisor and checked the recommendation status.

# Practical Lab

# Prerequisite – IAM Policies

**1. optimizer-api-family**

For general Cloud Advisor access:
```
Allow group <group_name> to manage optimizer-api-family in tenancy
```
A policy granting access to optimizer-api-family automatically includes access to optimizer-resource-metadata.

The same permission can also be granted at compartment level:
```
Allow group <group_name> to manage optimizer-api-family in compartment <compartment_name>
```
**2. optimizer-resource-action**

If an existing policy uses optimizer-resource-action:
```
Allow group <group_name> to manage optimizer-resource-action in compartment <compartment_name>
```
then an additional policy is required to view resource metadata:
```
Allow group <group_name> to manage optimizer-resource-metadata in compartment <compartment_name>
```
Resource metadata can also be granted at tenancy level:
```
Allow group <group_name> to manage optimizer-resource-metadata in tenancy
```
**Important:** Always check the existing policies first. If optimizer-api-family access is already granted, a separate optimizer- resource-metadata policy is generally not required. These policy examples are based on Oracle Cloud Advisor official documentation.

# Steps-by step Guide

# Step 1: Open Cloud Advisor

Go to OCI Console: Navigation Menu → Governance & Administration → Cloud Advisor → Recommendations

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 8 47 11 PM" src="https://github.com/user-attachments/assets/4cb42bc2-833d-4713-bea4-67add890c98e" />

# Step 2: Check the Recommendations

Review each recommendation based on these columns:

* **Recommendation type** – The recommended action identified by Cloud Advisor.

* **Count** – Number of resources affected by the recommendation.

* **Service** – OCI service associated with the recommendation.

* **Category** – Recommendation category, such as Cost Management, Performance, or High Availability.

* **Estimated monthly savings** – Estimated monthly cost savings from implementing the recommendation, when applicable.

* **% of monthly bill** – Estimated savings as a percentage of the monthly bill.

* **Importance** – Importance level of the recommendation.

**Status** – Current status of the recommendation, such as Pending or Implemented.

Recommendations in Cloud Advisor mainly fall into these categories:

**1.Cost Management**

**2.Performance**

**3.High Availability**

Identify a suitable Pending recommendation for remediation.

For this implementation, the selected recommendation is:

Enable performance auto-tuning for detached boot volumes

* **Service:** Block Storage

* **Category:** Performance

Click the Recommendation type to open its details.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 8 54 58 PM" src="https://github.com/user-attachments/assets/acce215b-21d4-4189-a36e-1a81f81e60bc" />

# Step 3: Open the Recommendation and Review Affected Resources

Click the Enable performance auto-tuning for detached boot volumes recommendation to open its details page.

Review the recommendation details and open the Resource recommendations section.

Review the affected boot volumes and their current status.

For this implementation, I select:

amazon_app_server_backup (Boot Volume)

Before proceeding, verify that the selected resource is Available and is the correct boot volume.

<img width="1440" height="900" alt="Screenshot 2026-10-22 at 9 06 04 PM" src="https://github.com/user-attachments/assets/5af3da02-1149-494e-a173-f9911899b4c9" />
























