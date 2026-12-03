# AWS Basics
## Understanding Cloud Computing and Amazon Web Services

---

# 1. Cloud Computing

Cloud computing is a technology that allows users to access computing resources such as servers, storage, databases, and networking over the internet.

In traditional computing, companies had to purchase physical servers, install them in their offices or data centres, and manage their hardware. This required a significant investment in equipment, electricity, maintenance, and technical support.

Cloud computing changed this approach. Instead of purchasing physical infrastructure, companies can rent computing resources from cloud providers and use them whenever required.

For example, if a company wants to host a website, it can rent a virtual server from a cloud provider instead of purchasing and maintaining its own physical server.

### 1.1 How Cloud Computing Works

Cloud providers maintain large data centres containing physical servers, storage devices, and networking equipment.

These resources are made available to customers through the internet.

The customer can select the required resources, configure them, and start using them without directly handling the physical hardware.

**Basic working process:**

1. A cloud provider maintains physical infrastructure.
2. Customers request computing resources through the cloud platform.
3. The provider allocates the required resources.
4. Customers deploy their applications or store their data.
5. Customers pay according to their usage and selected pricing model.

### 1.2 Advantages of Cloud Computing

- **Cost Reduction:** No need to purchase expensive physical servers.
- **Scalability:** Resources can be increased or decreased according to business requirements.
- **Flexibility:** Services can be accessed whenever and wherever required.
- **Availability:** Cloud providers offer infrastructure designed to keep applications accessible.
- **Maintenance:** The cloud provider manages the underlying physical infrastructure.
- **Backup and Recovery:** Cloud services provide options for storing backups and recovering data.

### 1.3 Examples of Cloud Computing

Some common examples of cloud computing in everyday life include:

- Google Drive – Stores files and documents online.
- Gmail – Provides email services over the internet.
- Netflix – Uses cloud infrastructure to deliver content.
- Microsoft 365 – Provides online productivity applications.

---

# 2. What is AWS?

AWS stands for **Amazon Web Services**.

It is a cloud computing platform provided by Amazon that offers different services such as virtual servers, storage, databases, networking, security, and application deployment.

AWS allows individuals, startups, and large organizations to build and operate applications without maintaining their own physical infrastructure.

Instead of purchasing a physical server, a company can use Amazon EC2 to launch a virtual server and host its application.

AWS follows a pay-as-you-go model for many of its services, meaning customers generally pay for the resources they consume.

### 2.1 Why Do Companies Use AWS?

- To host websites and applications.
- To store files, images, and business data.
- To manage databases.
- To run applications without purchasing physical servers.
- To handle increasing website traffic.
- To build reliable and scalable infrastructure.

### 2.2 AWS Infrastructure

AWS operates a global infrastructure that consists of multiple geographical locations.

The three important components are:

**1. Regions**

A Region is a geographical area where AWS operates its infrastructure.

For example, AWS has a Mumbai Region in India.

**2. Availability Zones (AZs)**

Availability Zones are separate and isolated locations within an AWS Region.

They help organizations distribute applications across multiple locations to improve availability.

**3. Edge Locations**

Edge Locations help deliver content closer to users, reducing loading time and network latency.

Amazon CloudFront uses these locations for content delivery.

---

# 3. Important AWS Services

AWS offers hundreds of cloud services. Each service is designed to perform a particular task.

For now, we will focus on some important services related to computing and application deployment.

## 3.1 Amazon EC2 (Elastic Compute Cloud)

Amazon EC2 is one of the most commonly used AWS services.

It provides virtual servers in the cloud, allowing users to run applications without purchasing physical servers.

These virtual servers are called **EC2 Instances**.

An EC2 instance works similarly to a regular computer or server. It has computing power, memory, storage, and an operating system.

Users can select the required configuration depending on their application requirements.

### Why is EC2 Used?

- Hosting websites and web applications.
- Running backend applications.
- Deploying APIs.
- Running databases and development environments.
- Performing computing tasks.
- Hosting applications that require dedicated server resources.

### How EC2 Works

1. Open the AWS Management Console.
2. Navigate to the EC2 service.
3. Select Launch Instance.
4. Choose an operating system such as Ubuntu or Amazon Linux.
5. Select an instance type based on CPU and memory requirements.
6. Configure storage and network settings.
7. Launch the instance.

After launching, users can connect to the instance and install the required software.

### Important EC2 Terminology

| Term | Meaning |
|---|---|
| Instance | A virtual server running on AWS |
| AMI | Amazon Machine Image; a template used to launch an instance |
| Instance Type | Defines the computing capacity, including CPU and memory |
| Key Pair | Used to authenticate and securely connect to an instance |
| Security Group | Acts as a virtual firewall controlling incoming and outgoing traffic |
| EBS | Elastic Block Store; provides persistent block storage for EC2 |
| Elastic IP | A static public IPv4 address that can be associated with an instance |

### Example

Suppose we develop a website using Python and FastAPI.

Instead of hosting it on our personal computer, we can launch an Ubuntu EC2 instance, install Python, configure FastAPI, and deploy our application.

The application can then be accessed through the server's public IP address, provided the required network and security configurations are in place.

---

## 3.2 Amazon ECS (Elastic Container Service)

Amazon ECS is a container management service provided by AWS.

It allows users to deploy, manage, and scale containerized applications.

A container packages an application along with its dependencies, making it easier to run consistently across different environments.

ECS helps manage these containers without requiring users to manually handle every deployment and management task.

### Why is ECS Used?

- Running Docker containers.
- Deploying containerized applications.
- Managing multiple containers.
- Scaling applications.
- Automating container deployment.

### Example

Suppose we have a web application with three components:

- Frontend
- Backend
- Database

We can use Docker to package the application components and Amazon ECS to manage the deployment of the containers.

ECS supports two main infrastructure options:

- **AWS Fargate:** Runs containers without requiring users to manage the underlying servers.
- **Amazon EC2:** Runs containers on EC2 instances that the customer manages.

---

## 3.3 Amazon EKS (Elastic Kubernetes Service)

Amazon EKS is a managed Kubernetes service provided by AWS.

It allows users to run and manage Kubernetes clusters on AWS without having to manage the entire Kubernetes control plane themselves.

Kubernetes is an open-source platform used to automate the deployment, scaling, and management of containerized applications.

EKS is particularly useful when applications contain multiple services and require advanced container orchestration.

### Why is EKS Used?

- Managing large containerized applications.
- Automating application deployment.
- Scaling containers according to demand.
- Managing multiple application services.
- Supporting Kubernetes-based environments.

### Example

Suppose an organization runs several microservices, such as authentication, payments, notifications, and user management.

Instead of managing each container manually, the organization can use Amazon EKS to orchestrate and manage these services through Kubernetes.

---

## 3.4 Difference Between EC2, ECS, and EKS

These three services are related to computing, but they serve different purposes.

| Service | Purpose | Technology |
|---|---|---|
| EC2 | Provides virtual servers | Virtual Machines |
| ECS | Manages and runs containers | AWS Container Management |
| EKS | Manages Kubernetes clusters | Kubernetes |

**In simple words:**

- EC2 provides the virtual server.
- ECS manages containers.
- EKS manages containerized applications using Kubernetes.

---

## 3.5 Amazon S3 (Simple Storage Service)

Amazon S3 is an object storage service used to store and retrieve data over the internet.

It is commonly used for storing files, images, videos, backups, and application data.

### Common Uses

- Storing website images.
- Keeping application backups.
- Storing documents and videos.
- Hosting static website files.
- Storing large amounts of data.

**Example:** A photo-sharing application can use Amazon S3 to store images uploaded by users.

---

## 3.6 Amazon RDS (Relational Database Service)

Amazon RDS is a managed relational database service.

It allows users to create and manage databases without handling all the underlying database infrastructure themselves.

AWS manages several administrative tasks, including automated backups, software patching, and infrastructure maintenance.

### Supported Database Engines

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server

**Example:** A blogging application can use Amazon RDS with PostgreSQL to store user accounts, blog posts, and comments.

---

# 4. Quick Revision

| Concept | Description |
|---|---|
| Cloud Computing | Accessing computing resources over the internet |
| AWS | Amazon's cloud computing platform |
| Region | Geographical location containing AWS infrastructure |
| Availability Zone | Isolated infrastructure location within a Region |
| EC2 | Provides virtual servers |
| ECS | Manages containerized applications |
| EKS | Managed Kubernetes service |
| S3 | Object storage service |
| RDS | Managed relational database service |
| AMI | Template used to launch EC2 instances |
| EBS | Persistent block storage for EC2 |
| Security Group | Controls network traffic to and from resources |

---

# 5. Conclusion

Cloud computing allows businesses to use computing resources without investing in and maintaining physical infrastructure.

Amazon Web Services provides a wide range of services that make it easier to develop, deploy, and manage applications.

Understanding services such as EC2, ECS, EKS, S3, and RDS is an important first step towards learning AWS and cloud infrastructure.
