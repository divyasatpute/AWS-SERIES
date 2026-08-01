# ☁️ AWS Cloud Computing — Beginner Friendly Notes

> **Goal:** AWS अगदी ZERO पासून समजून घेणे.  
> या notes अशा पद्धतीने बनवल्या आहेत की Cloud Computing पहिल्यांदा शिकणाऱ्यालाही AWS सहज समजेल. 🚀

---

## 📚 Table of Contents

1. [What is AWS?](#1-what-is-aws)
2. [Why Do We Need AWS?](#2-why-do-we-need-aws)
3. [AWS as IaaS](#3-aws-as-iaas)
4. [Pay-As-You-Go Model](#4-pay-as-you-go-model)
5. [Creating an AWS Account](#5-creating-an-aws-account)
6. [Root User and IAM](#6-root-user-and-iam)
7. [AWS History](#7-aws-history)
8. [AWS Services](#8-aws-services)
9. [AWS Global Infrastructure](#9-aws-global-infrastructure)
10. [AWS Region](#10-aws-region)
11. [Availability Zone](#11-availability-zone)
12. [Data Center](#12-data-center)
13. [Why Multiple Availability Zones?](#13-why-multiple-availability-zones)
14. [AWS Regions in India](#14-aws-regions-in-india)
15. [Quick Revision](#15-quick-revision)
16. [Interview Questions](#16-interview-questions)

---

# 1. What is AWS?

## ☁️ AWS stands for Amazon Web Services

**AWS (Amazon Web Services)** is a Cloud Computing platform provided by **Amazon**.

AWS provides different IT resources and services through the Internet.

For example:

- 🖥️ Servers
- 💾 Storage
- 🗄️ Databases
- 🌐 Networking
- 🔐 Security
- 📊 Monitoring
- 📈 Analytics
- ⚙️ Computing Power

Instead of buying physical servers and maintaining them ourselves, we can use AWS infrastructure.

---

## 🏠 Simple Real-Life Example

Imagine you need a house for only **6 months**.

You have two options.

### Option 1 — Build a House 🏗️

You need to:

- Buy land
- Buy materials
- Build the house
- Maintain it
- Spend a lot of money

### Option 2 — Rent a House 🏠

You simply:

- Find a house
- Use it
- Pay rent
- Leave when you don't need it

AWS works similarly.

Instead of:

```text
Buying Server
      ↓
Buying Storage
      ↓
Setting Up Network
      ↓
Maintaining Hardware
      ↓
Running Application
```

We can use:

```text
        AWS CLOUD ☁️
             │
     ┌───────┼────────┐
     │       │        │
     ▼       ▼        ▼
  Server   Storage   Database
     │       │        │
     └───────┼────────┘
             ▼
       Our Application
```

### ⭐ Simple Definition

> **AWS is a cloud platform provided by Amazon that allows us to use IT resources over the Internet.**

---

# 2. Why Do We Need AWS?

Suppose we developed an application.

Example:

```text
Shopping Application 🛒
```

To run this application, we may need:

```text
Application
    │
    ├── Server
    ├── Storage
    ├── Database
    ├── Network
    ├── Security
    ├── Monitoring
    └── Load Balancer
```

Traditionally, companies had to purchase and maintain much of this infrastructure themselves.

That can require:

- 💰 High initial cost
- 👨‍🔧 Hardware maintenance
- 🏢 Physical space
- ⚡ Electricity
- 🌐 Networking
- 🔐 Security
- 📈 Capacity planning

AWS allows us to use cloud resources according to our requirements.

---

## 🚀 Major Advantage

If we use AWS Cloud, developers can spend more time focusing on:

```text
Development
     +
Business
     +
Customers
     +
Application Features
```

while AWS manages much of the underlying cloud infrastructure.

---

# 3. AWS as IaaS

One important Cloud Computing model is:

# IaaS

### IaaS stands for:

> **Infrastructure as a Service**

It means we can use infrastructure resources as a service instead of purchasing all physical infrastructure ourselves.

Examples include:

- Virtual Machines
- Storage
- Networking
- Load Balancers

---

## 🍕 Easy Example

Imagine ordering Pizza.

When you order pizza, you don't need to:

```text
Grow Wheat
    ↓
Make Flour
    ↓
Make Cheese
    ↓
Build Oven
    ↓
Make Pizza
```

You simply order the service.

Similarly, with cloud infrastructure:

```text
Need Server
    ↓
Open AWS
    ↓
Choose Resource
    ↓
Configure It
    ↓
Use It
```

---

> [!NOTE]
> AWS is **not only IaaS**. AWS also provides managed databases, serverless computing, containers, analytics, AI/ML and many other managed services.

---

# 4. Pay-As-You-Go Model

AWS commonly uses a:

# 💳 Pay-As-You-Go Model

Simple meaning:

> **You pay according to the AWS resources/services you use and their pricing model.**

---

## 📱 Postpaid Bill Example

Think about a postpaid mobile connection.

```text
Use Mobile Service
        ↓
Usage is Calculated
        ↓
Bill Generated
        ↓
Pay the Bill
```

AWS can work similarly.

```text
Use AWS Resource
        ↓
Usage is Measured
        ↓
Charges are Calculated
        ↓
Pay According to Usage
```

Billing can depend on things such as:

- ⏱️ Running time
- 💾 Storage
- 🌐 Data transfer
- 📩 Number of requests
- ⚙️ Resource configuration

---

> [!IMPORTANT]
> Different AWS services have different pricing models. Always check the pricing of a service before using it.

---

# 5. Creating an AWS Account

To use AWS Cloud services, we first need an:

# AWS Account

Official AWS Website:

**https://aws.amazon.com/**

Basic process:

```text
Open AWS Website
       ↓
Create AWS Account
       ↓
Set Account Credentials
       ↓
Complete Required Setup
       ↓
Secure Root User
       ↓
Create Daily-Use Access
       ↓
Start Using AWS
```

> [!WARNING]
> AWS may require billing/payment information during account creation, and some resources can generate charges.

---

# 6. Root User and IAM

This is a very important AWS concept. 🔥

When an AWS account is created, AWS creates a highly privileged identity called:

# 👑 AWS Account Root User

The Root User initially has complete access to the AWS account.

Think about the Root User as:

> 🔑 **Master Key of your AWS Account**

---

## Root User Diagram

```text
              AWS ACCOUNT
                   │
                   ▼
              ROOT USER 👑
                   │
          ┌────────┼────────┐
          │        │        │
          ▼        ▼        ▼
      Billing   Security   Account
                           Control
```

Because the Root User has extremely powerful permissions, we should protect it carefully.

---

## 🔐 Root User Best Practices

AWS recommends:

- ✅ Enable MFA
- ✅ Protect root credentials
- ❌ Don't use Root User for everyday work
- ❌ Don't create Root access keys unless absolutely necessary
- ✅ Use IAM / IAM Identity Center for regular access
- ✅ Use temporary credentials where possible

---

# 👤 What is IAM?

IAM stands for:

# Identity and Access Management

IAM helps us control:

> **WHO can access AWS and WHAT they are allowed to do.**

---

## 🏫 School Example

Imagine AWS is a school.

```text
School
  │
  ├── Owner 👑
  │
  ├── Principal
  │
  ├── Teacher
  │
  ├── Student
  │
  └── Security Guard
```

Everyone should not have the same permissions.

For example:

| Person | Permission |
|---|---|
| 👑 Owner | Full control |
| 👩‍🏫 Teacher | Manage classes |
| 👨‍🎓 Student | Access learning resources |
| 👮 Security | Security-related access |

IAM works in a similar way.

---

## IAM Example

```text
              AWS ACCOUNT
                   │
          ┌────────┴────────┐
          │                 │
          ▼                 ▼
      Root User            IAM
                             │
                  ┌──────────┼──────────┐
                  │          │          │
                  ▼          ▼          ▼
               Users       Roles     Policies
```

---

## ❗ Important Correction

Sometimes beginner notes say:

```text
AWS has two types of accounts:

1. Root Account
2. IAM Account
```

This is **not technically correct**.

A better understanding is:

```text
AWS ACCOUNT
     │
     ├── Root User
     │
     ├── IAM Users
     │
     ├── IAM Roles
     │
     ├── IAM Policies
     │
     └── IAM Identity Center Access
```

An IAM User is an **identity inside an AWS Account**.

It is not a completely separate AWS account.

---

### ⭐ Remember

> **Root User = Master authority of AWS Account**

> **IAM = Controls who can access AWS and what they can do**

---

# 7. AWS History

AWS started offering cloud infrastructure services in:

# 📅 2006

Before cloud computing became popular, businesses commonly had to:

```text
Buy Physical Servers
        ↓
Setup Data Center
        ↓
Configure Network
        ↓
Install Software
        ↓
Maintain Hardware
        ↓
Run Application
```

Cloud computing changed this approach.

Now:

```text
Open AWS
    ↓
Choose Service
    ↓
Configure Resource
    ↓
Launch
    ↓
Use
```

Resources can often be provisioned much faster than purchasing physical hardware.

---

# 8. AWS Services

AWS provides a very large number of cloud services.

We don't need to learn every AWS service.

We choose services according to our business or application requirements.

---

## Important AWS Service Categories

| Requirement | AWS Service Examples |
|---|---|
| 🖥️ Compute | Amazon EC2, AWS Lambda |
| 💾 Storage | Amazon S3, Amazon EBS |
| 🗄️ Database | Amazon RDS, DynamoDB |
| 🌐 Networking | Amazon VPC |
| ⚖️ Load Balancing | Elastic Load Balancing |
| 🔐 Identity & Security | AWS IAM, AWS KMS |
| 📊 Monitoring | Amazon CloudWatch |
| 📈 Auto Scaling | EC2 Auto Scaling |
| 🐳 Containers | Amazon ECS |
| ☸️ Kubernetes | Amazon EKS |
| 📩 Messaging | Amazon SNS, Amazon SQS |
| 📊 Analytics | Amazon Athena, Redshift |

---

## Application Example

```mermaid
flowchart TD
    A[👨‍💻 Developer] --> B[☁️ AWS Cloud]

    B --> C[🖥️ Compute]
    B --> D[💾 Storage]
    B --> E[🗄️ Database]
    B --> F[🌐 Networking]
    B --> G[🔐 Security]
    B --> H[📊 Monitoring]

    C --> I[🚀 Application]
    D --> I
    E --> I
    F --> I
```

---

# 9. AWS Global Infrastructure

AWS provides cloud services around the world using its:

# 🌍 Global Infrastructure

For beginners, two very important concepts are:

```text
AWS Global Infrastructure
          │
          ▼
        Region
          │
          ▼
 Availability Zones
          │
          ▼
     Data Centers
```

---

## Simple Diagram

```mermaid
flowchart TD

    AWS[☁️ AWS Global Infrastructure]

    AWS --> R1[🌍 Region]
    
    R1 --> AZ1[🏢 Availability Zone A]
    R1 --> AZ2[🏢 Availability Zone B]
    R1 --> AZ3[🏢 Availability Zone C]

    AZ1 --> DC1[🖥️ One or More Data Centers]
    AZ2 --> DC2[🖥️ One or More Data Centers]
    AZ3 --> DC3[🖥️ One or More Data Centers]
```

---

# 10. AWS Region

A **Region** is a separate geographic area where AWS operates cloud infrastructure.

Examples:

```text
🌍 Mumbai
🌍 Hyderabad
🌍 Singapore
🌍 Frankfurt
🌍 N. Virginia
```

---

## 🏢 Company Branch Example

Imagine a company has offices in different cities.

```text
              COMPANY
                 │
       ┌─────────┼─────────┐
       │         │         │
       ▼         ▼         ▼
     Pune      Mumbai   Hyderabad
```

AWS works similarly.

```text
                AWS
                 │
       ┌─────────┼──────────┐
       │         │          │
       ▼         ▼          ▼
     Mumbai   Hyderabad   Singapore
     Region     Region      Region
```

---

## Region Codes

Every AWS Region has a Region Code.

| Region | Code |
|---|---|
| 🇮🇳 Mumbai | `ap-south-1` |
| 🇮🇳 Hyderabad | `ap-south-2` |
| 🇺🇸 N. Virginia | `us-east-1` |

---

### ⭐ Remember

> **Region = Geographic Area**

---

# 11. Availability Zone

Inside one AWS Region, we have multiple:

# 🏢 Availability Zones (AZ)

Example:

```text
           Mumbai Region
            ap-south-1
                 │
        ┌────────┼────────┐
        │        │        │
        ▼        ▼        ▼
       AZ       AZ       AZ
```

Availability Zones are designed to be isolated from each other while still having fast network connectivity between them.

---

### ⭐ Remember

```text
1 Region
   ↓
Multiple Availability Zones
```

---

# 12. Data Center

A **Data Center** is a physical facility containing computing infrastructure.

It may contain:

```text
Data Center
    │
    ├── 🖥️ Servers
    ├── 🌐 Networking Equipment
    ├── ⚡ Power Systems
    ├── ❄️ Cooling Systems
    ├── 🔐 Physical Security
    └── 💾 Storage Infrastructure
```

---

## ❗ Important Concept

Do not simply remember:

```text
AZ = One Data Center ❌
```

AWS explains that an Availability Zone consists of:

> **One or more discrete data centers with redundant power, networking and connectivity.**

Correct understanding:

```text
AWS Region
    │
    ├── Availability Zone A
    │        │
    │        └── One or More Data Centers
    │
    ├── Availability Zone B
    │        │
    │        └── One or More Data Centers
    │
    └── Availability Zone C
             │
             └── One or More Data Centers
```

---

# 13. Why Multiple Availability Zones?

This is a very important architecture concept. 🔥

Suppose our application is running only in:

```text
Availability Zone A
```

Architecture:

```text
Users
  │
  ▼
Server
  │
  ▼
AZ-A
```

Now imagine AZ-A has a major failure.

```text
Users
  │
  ▼
AZ-A ❌
  │
Server ❌
```

Our application may become unavailable.

---

# ✅ Better Architecture — Multi-AZ

Instead of keeping everything in one AZ:

```text
                  USERS
                    │
                    ▼
              LOAD BALANCER
                    │
          ┌─────────┼─────────┐
          │         │         │
          ▼         ▼         ▼
        AZ-A      AZ-B      AZ-C
          │         │         │
          ▼         ▼         ▼
       Server     Server    Server
```

If one AZ fails:

```text
AZ-A ❌

AZ-B ✅
AZ-C ✅
```

Properly designed resources in healthy Availability Zones can continue serving users.

---

## 🛡️ Why Multi-AZ?

Multi-AZ architecture helps improve:

- ✅ High Availability
- ✅ Fault Tolerance
- ✅ Application Reliability
- ✅ Disaster Resilience

---

### ⭐ Important Rule

> **For important production applications, use multiple Availability Zones where the architecture and AWS service support it.**

---

# 14. AWS Regions in India

Older AWS notes sometimes mention:

```text
India has only one AWS Region — Mumbai
```

⚠️ This information is outdated.

AWS currently has two Regions in India:

| AWS Region | Region Code | AZs |
|---|---|---:|
| 🇮🇳 Asia Pacific (Mumbai) | `ap-south-1` | 3 |
| 🇮🇳 Asia Pacific (Hyderabad) | `ap-south-2` | 3 |

---

## 🇮🇳 AWS India Infrastructure

```text
                    INDIA 🇮🇳
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼                         ▼
   Mumbai Region              Hyderabad Region
   ap-south-1                 ap-south-2
          │                         │
     ┌────┼────┐               ┌────┼────┐
     │    │    │               │    │    │
     ▼    ▼    ▼               ▼    ▼    ▼
     AZ   AZ   AZ              AZ   AZ   AZ
```

---

# 15. Quick Revision

| Question | Answer |
|---|---|
| What is AWS? | Amazon Web Services |
| Who provides AWS? | Amazon |
| What does AWS provide? | Cloud services |
| What is IaaS? | Infrastructure as a Service |
| What is Pay-As-You-Go? | Pay according to usage/pricing |
| What is Root User? | Highly privileged AWS account identity |
| What is IAM? | Identity and Access Management |
| Should we use Root daily? | ❌ No |
| What is Region? | Separate geographic area |
| What is AZ? | Isolated location inside a Region |
| Does one Region have multiple AZs? | ✅ Yes |
| Is one AZ always one Data Center? | ❌ No |
| Why Multi-AZ? | High Availability & Fault Tolerance |
| AWS Regions in India? | Mumbai & Hyderabad |
| Mumbai Region Code? | `ap-south-1` |
| Hyderabad Region Code? | `ap-south-2` |

---

# 16. Interview Questions

## Q1. What is AWS?

**Answer:**

AWS stands for **Amazon Web Services**.

It is Amazon's Cloud Computing platform that provides services such as:

- Compute
- Storage
- Database
- Networking
- Security
- Monitoring

over the Internet.

---

## Q2. What is IaaS?

**Answer:**

IaaS stands for:

**Infrastructure as a Service**

It allows us to use infrastructure resources such as:

- Virtual Machines
- Storage
- Networking

without purchasing all physical hardware ourselves.

---

## Q3. What is Pay-As-You-Go?

**Answer:**

Pay-As-You-Go means we pay according to the AWS resources and services we consume based on their pricing model.

---

## Q4. What is an AWS Region?

**Answer:**

An AWS Region is a separate geographic area where AWS operates cloud infrastructure.

Example:

```text
Mumbai → ap-south-1
```

---

## Q5. What is an Availability Zone?

**Answer:**

An Availability Zone is an isolated location inside an AWS Region.

Each Availability Zone consists of one or more data centers.

---

## Q6. What is a Data Center?

**Answer:**

A Data Center is a physical facility containing infrastructure such as:

- Servers
- Storage
- Networking equipment
- Power
- Cooling
- Security systems

---

## Q7. Why do we use Multiple Availability Zones?

**Answer:**

We use multiple Availability Zones to improve:

- High Availability
- Fault Tolerance
- Reliability

If one AZ has a failure, a properly designed application can continue running using resources in another healthy AZ.

---

## Q8. What is IAM?

**Answer:**

IAM stands for:

**Identity and Access Management**

IAM controls:

```text
WHO can access AWS
        +
WHAT they can do
```

---

## Q9. Root User vs IAM User?

| Root User | IAM User |
|---|---|
| Created with AWS Account | Created inside AWS Account |
| Very powerful access | Permissions can be restricted |
| Should not be used daily | Can be used for assigned tasks |
| Secure with MFA | Follow least-privilege permissions |

---

## Q10. How many AWS Regions are in India?

AWS currently has **two Regions in India**:

```text
Mumbai
ap-south-1

Hyderabad
ap-south-2
```

---

# 🧠 AWS Memory Trick

Remember this flow:

```text
                    ☁️ AWS
                       │
                       ▼
              Rent IT Resources
                       │
                       ▼
                Pay for Usage
                       │
                       ▼
                 🌍 REGION
                       │
                       ▼
            🏢 AVAILABILITY ZONE
                       │
                       ▼
              🖥️ DATA CENTERS
```

And for security:

```text
AWS ACCOUNT
     │
     ├── 👑 Root User
     │
     └── 🔐 IAM
           │
           ├── Users
           ├── Roles
           └── Policies
```

---

# 🎯 Final Summary

AWS allows businesses to build and run applications using cloud resources instead of purchasing and maintaining all physical infrastructure themselves.

Remember:

```text
AWS
 ↓
Cloud Computing
 ↓
Infrastructure / Managed Services
 ↓
Pay for Usage
 ↓
Regions
 ↓
Availability Zones
 ↓
Data Centers
 ↓
High Availability
```

The most important beginner concepts are:

> ☁️ **AWS → Pay-As-You-Go → Root/IAM → Region → Availability Zone → Data Center → Multi-AZ**

Once these concepts are clear, learning services such as:

- EC2
- S3
- IAM
- VPC
- RDS
- CloudWatch

becomes much easier. 🚀

---

# 📖 Official AWS References

- AWS Official Website: https://aws.amazon.com/
- About AWS: https://aws.amazon.com/about-aws/
- AWS Regions: https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html
- Regions & Availability Zones: https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html
- AWS Root User: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html
- IAM Best Practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

---

# ⭐ Happy Learning!

If these notes helped you:

⭐ **Star this Repository**

🍴 **Fork it for your practice**

📚 **Keep Learning AWS**

☁️ **Learn → Practice → Build → Deploy**

---

### Made with ❤️ for Cloud & DevOps Learners

**Teacode1122 | AWS Learning Notes ☁️🚀**
