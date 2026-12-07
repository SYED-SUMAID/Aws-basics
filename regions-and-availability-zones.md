# AWS Regions and Availability Zones

## 1. AWS Regions

An AWS Region is a geographical area where Amazon Web Services has its data centers.

AWS has multiple regions around the world, allowing users to deploy their applications closer to their customers.

**Key Points:**
- Each region is located in a different geographical area.
- Regions operate independently of each other.
- Users can choose a region based on latency, cost and data residency requirements.
- Not every AWS service is available in every region.

**Example:**

If most of your customers are in India, you might choose the Mumbai Region to reduce network latency.

![alt text](<Screenshot From 2026-12-07 22-16-50.png>)
---
## 2. Availability Zones (AZs)

An Availability Zone is one or more isolated data centers within an AWS Region.

Availability Zones are designed to operate independently while remaining connected through low-latency networks.

**Key Points:**
- Every AWS Region has multiple Availability Zones.
- Each AZ has independent power, networking and connectivity infrastructure.
- AZs help improve application availability and fault tolerance.
- Applications can run across multiple AZs to reduce the impact of failures.

## 3. Region vs Availability Zone

| AWS Region | Availability Zone |
|---|---|
| Geographical area | Isolated location within a region |
| Contains multiple AZs | Exists inside a region |
| Helps with geographical deployment | Helps with fault tolerance |
| Example: Mumbai | Example: ap-south-1a |

## 4. Practical Example

Imagine you are hosting a web application on AWS.

You deploy your application in the Mumbai Region using two Availability Zones.

- If one AZ experiences a failure, the application can continue running in the other AZ.
- This improves availability and reduces the risk of downtime.

---

