# AWS Identity and Access Management (IAM)

IAM stands for **Identity and Access Management**. It is an AWS service used to manage identities and control access to AWS resources.

In simple terms, IAM decides who can access your AWS account, which services they can use, and what actions they are allowed to perform.

For example, in a company, a developer might need access to EC2 instances, while another employee might only need access to S3 buckets. IAM makes it possible to manage these permissions separately.

---

## Why Do We Need IAM?

Imagine an organization where several employees work with AWS. Giving everyone full access to the AWS account would create unnecessary security risks.

IAM helps organizations:

- Control who can access AWS resources.
- Assign permissions according to job responsibilities.
- Prevent unauthorized access.
- Manage users and their access centrally.
- Protect sensitive resources and information.
- Follow the principle of least privilege.

## Core Components of IAM

IAM mainly works with four important components.

### 1. IAM Users

An IAM user represents an individual or application that needs access to AWS.

A user can have credentials such as a console password or access keys, depending on how they access AWS.

**Example:** A developer who needs permission to work with EC2 instances.

### 2. IAM Groups

An IAM group is a collection of IAM users. Instead of assigning the same permissions to every user individually, we can assign permissions to a group.

Users in that group receive the permissions assigned to it.

**Example:** A company creates a group called `Developers` and adds all its developers to that group.

### 3. IAM Policies

IAM policies are documents that define what actions are allowed or denied.

They specify:
- Which actions can be performed.
- Which AWS resources those actions apply to.
- Whether the actions are allowed or denied.

Policies are generally written in JSON format.

**Example:** A policy can allow a user to view files in an S3 bucket but prevent them from deleting those files.

### 4. IAM Roles

An IAM role provides temporary permissions to an entity that needs access to AWS resources.

Unlike IAM users, roles are not associated with permanent passwords or access keys. They provide temporary security credentials when assumed.

**Example:** An EC2 instance can use an IAM role to access files stored in an S3 bucket without storing AWS access keys inside the instance.

---

## Types of IAM Policies

AWS provides different ways to create and manage policies.

| Policy Type | Description |
| --- | --- |
| AWS Managed Policies | Policies created and maintained by AWS. |
| Customer Managed Policies | Policies created and managed by the AWS account administrator. |
| Inline Policies | Policies directly attached to an individual user, group, or role. |

## How IAM Permissions Work

IAM uses policies to determine whether an action should be allowed or denied.

For example:

Suppose a user needs access to an S3 bucket.

- The administrator creates an IAM policy.
- The policy allows the user to view objects in the bucket.
- The policy is attached to the user or an appropriate group.
- The user can now perform the permitted actions.

By default, AWS denies requests unless permission is explicitly allowed. An explicit deny in a policy overrides an allow.

---

## Principle of Least Privilege

The principle of least privilege means providing only the permissions necessary to perform a particular task.

For example, if an employee only needs to view files in an S3 bucket, there is no reason to give that employee permission to delete files or modify the entire bucket.

This approach reduces security risks and helps protect AWS resources.

---

## Root User vs IAM User

When an AWS account is created, AWS provides a root user.

The root user has complete access to the AWS account, while IAM users receive permissions according to their assigned policies.

| Root User | IAM User |
| --- | --- |
| Created when an AWS account is opened. | Created by an administrator. |
| Has full access to the account. | Has assigned permissions. |
| Should not be used for everyday activities. | Can be used for regular authorized tasks. |
| Should be protected with MFA. | Should also use MFA. |

**Important:** The root user should be reserved for tasks that specifically require root access.

---

## IAM Security Best Practices

Some important practices for maintaining IAM security:

1. Enable Multi-Factor Authentication (MFA).
2. Avoid using the root user for everyday activities.
3. Never share passwords or access keys.
4. Give users only the permissions they need.
5. Use IAM roles for applications and AWS services.
6. Review permissions regularly.
7. Avoid creating unnecessary IAM users and access keys.

---

## Real-World Example

Consider a company with three departments:

| Department | Required AWS Access |
| --- | --- |
| Development Team | EC2 |
| Storage Team | S3 |
| Administration Team | Administrative resources |

Using IAM, the administrator can create three groups and assign different policies to each group.

Employees can then be added to their respective groups.

This makes permission management easier and ensures that employees only have access to the resources required for their work.

---

## Key Takeaways

- IAM stands for Identity and Access Management.
- IAM controls access to AWS resources.
- Users represent individual identities.
- Groups organize users with similar permissions.
- Policies define permissions.
- Roles provide temporary access to AWS resources.
- Least privilege is an important security principle.
- MFA adds another layer of account protection.

## Conclusion

IAM is one of the fundamental security services in AWS. It helps manage identities, control permissions, and protect cloud resources.

Understanding IAM is important before working with services such as EC2, S3, and other AWS resources.

![alt text](<Screenshot From 2026-12-09 22-10-50.png>)
---

**Official Documentation:** [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)