# Module 1: Introduction to Terraform

> **Goal:** By the end of this module, you will understand **what Terraform is, why it exists, how it works, and where companies use it in the real world.**

---

# 1. What is Infrastructure?

Before learning Terraform, let's understand **Infrastructure**.

Infrastructure means **all the resources required to run an application.**

For example, suppose you build an e-commerce website.

You don't only need the application code.

You also need:

* Servers (EC2)
* Database (RDS)
* Storage (S3)
* Networking (VPC)
* Security Groups
* Load Balancer
* DNS
* SSL Certificate

All these together are called **Infrastructure**.

### Example

Amazon's website runs on thousands of servers.

Infrastructure includes:

* 5000+ EC2 Instances
* Hundreds of Databases
* Multiple VPCs
* Load Balancers
* Kubernetes Clusters
* Storage Buckets

Without infrastructure, application code is useless.

---

# 2. What is Infrastructure as Code (IaC)?

Earlier, engineers created infrastructure manually.

For example:

Login AWS Console
↓
Click EC2
↓
Launch Instance
↓
Choose AMI
↓
Choose Instance Type
↓
Select VPC
↓
Select Security Group
↓
Launch

Now imagine creating **500 servers**.
Doing this manually would take hours and mistakes are very common.

Instead, we write infrastructure in a file.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t2.micro"
}
```

Now Terraform reads this file and creates the server automatically.

This concept is called

> **Infrastructure as Code (IaC)**

Meaning:

> "Instead of clicking buttons, write code."

---

## Real World Scenario

Suppose your company has

* Development Environment
* QA Environment
* UAT Environment
* Production Environment

Each environment needs

* 15 EC2
* 2 Load Balancers
* 3 Databases
* 20 Security Groups
* IAM Roles

Without IaC

DevOps Engineer manually creates around **160 resources**.

With IaC

Run

```
terraform apply
```

Everything is created automatically.

---

# 3. Problems Before Terraform

Imagine you join a company.

Manager says

"Create 60 EC2 servers."

Manual Process

```
Login AWS

↓

Create EC2

↓

Repeat 60 times

↓

Create Security Groups

↓

Create IAM

↓

Attach Storage

↓

Configure Networking
```

Problems:

❌ Time consuming

❌ Human mistakes

❌ Different configurations

❌ Hard to recreate

❌ No version control

❌ Difficult rollback

---

## Example

Developer says

"My server is not working."

You ask

"How was it created?"

Answer:

"I clicked something last year."

Nobody remembers the exact settings.

---

Terraform solves this.

Everything is stored inside code.

---

# 4. What is Terraform?

Terraform is an **Infrastructure as Code (IaC)** tool developed by **HashiCorp**.

It allows you to create, modify, and delete infrastructure using code.

Instead of clicking in AWS Console,

You write

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "company-logs"
}
```

Run

```
terraform apply
```

Terraform creates the bucket automatically.

---

## Simple Definition

Terraform is like a **construction engineer**.

You don't tell workers every day

"Put one brick here."

Instead,

You give them a **blueprint**.

Terraform works the same way.

Blueprint = Terraform Code

Construction = Infrastructure Creation

---

# 5. Why Terraform?

Imagine your company has

100 servers

50 databases

20 Kubernetes clusters

40 Load Balancers

Would you create all manually?

No.

Terraform provides:

* Automation
* Consistency
* Speed
* Repeatability
* Version Control
* Easy Rollback

---

Example

Instead of creating

```
50 EC2

50 Security Groups

50 EBS Volumes
```

You simply run

```
terraform apply
```

Everything gets created.

---

# 6. What Problems Does Terraform Solve?

## Problem 1

Manual Work

Terraform:

Automates everything.

---

## Problem 2

Different Engineers create resources differently.

Terraform:

Everyone uses same code.

---

## Problem 3

No Documentation

Terraform code itself becomes documentation.

---

## Problem 4

Configuration Drift

Production

```
8 EC2
```

Developer accidentally creates another EC2.

Terraform detects difference.

---

## Problem 5

Scaling

Need 100 servers?

Change

```hcl
count = 100
```

Done.

---

# 7. Terraform vs Manual AWS Console

| Manual               | Terraform             |
| -------------------- | --------------------- |
| Click buttons        | Write Code            |
| Slow                 | Fast                  |
| Human mistakes       | Consistent            |
| No version control   | Git Supported         |
| Hard rollback        | Easy rollback         |
| Difficult to repeat  | Repeatable            |
| Manual documentation | Code is documentation |

---

# 8. Terraform Architecture

Terraform follows a simple workflow.

```
Terraform Code (.tf)

↓

Terraform CLI

↓

Provider

↓

Cloud API

↓

Infrastructure
```

Let's understand each part.

---

## Terraform Code

This is your blueprint.

Example

```hcl
resource "aws_instance" "web" {

}
```

---

## Terraform CLI

CLI means Command Line Interface.

Commands like

```
terraform init

terraform plan

terraform apply
```

---

## Provider

Terraform doesn't know AWS by itself.

Providers teach Terraform how to communicate with a platform.

Examples:

AWS Provider

Azure Provider

Google Cloud Provider

VMware Provider

GitHub Provider

Kubernetes Provider

Docker Provider

Think of a provider as a **translator**.

Terraform speaks one language, while AWS, Azure, and Kubernetes each have their own APIs. The provider translates Terraform's requests into API calls that those platforms understand.

---

## Cloud API

Terraform sends API requests.

Example

```
Create EC2

↓

AWS API

↓

EC2 Created
```

---

# 9. Terraform Workflow

Every project follows the same flow.

```
Write Code

↓

terraform init

↓

terraform plan

↓

terraform apply

↓

Infrastructure Created
```

Later

```
Modify Code

↓

terraform apply

↓

Infrastructure Updated
```

Delete everything

```
terraform destroy
```

---

## Example

You want

One EC2

Write code

Run

```
terraform apply
```

EC2 appears.

Need another server?

Change code.

Run again.

Terraform creates only the missing server.

---

# 10. Terraform Lifecycle

```
Write Code

↓

Initialize

↓

Plan

↓

Apply

↓

Manage

↓

Destroy
```

This lifecycle repeats whenever infrastructure changes.

---

# 11. Terraform Use Cases

Terraform is not limited to AWS.

It can manage many kinds of infrastructure.

Examples:

* AWS Infrastructure
* Azure Infrastructure
* Google Cloud
* Kubernetes
* Docker
* GitHub Repositories
* GitLab Projects
* Databases
* DNS Records
* Cloudflare
* VMware
* Helm Charts

One tool can automate all of them through different providers.

---

# 12. Terraform Editions

### Terraform Open Source

* Free
* Runs on your machine
* Most commonly used for learning and many production setups

### Terraform Cloud

* Managed by HashiCorp
* Remote state storage
* Team collaboration
* Remote runs
* Policy management

### Terraform Enterprise

* Self-hosted
* Enterprise features
* Large organizations
* Compliance and governance

---

# 13. Real World Company Scenario

Suppose you join a company like **NSE**.

Developers say:

"We need a new QA environment."

Requirements:

* 10 EC2
* 1 RDS
* 2 Load Balancers
* 4 Security Groups
* 1 VPC
* 6 IAM Roles
* 3 S3 Buckets

Without Terraform

A DevOps engineer spends hours creating and checking each resource manually.

With Terraform

The team stores the infrastructure code in Git.

Pipeline:

```
Developer commits Terraform code

↓

Git Repository

↓

Jenkins Pipeline

↓

terraform init

↓

terraform plan

↓

Approval

↓

terraform apply

↓

AWS Infrastructure Created
```

Benefits:

* Every environment (Dev, QA, UAT, Prod) is created from the same code.
* Changes are reviewed through pull requests.
* Infrastructure can be recreated quickly if needed.
* The configuration is version-controlled and auditable.

This is why Terraform is a standard tool in modern DevOps teams.

---

# 14. Advantages of Terraform

* Infrastructure as Code
* Automation
* Faster deployments
* Reusable configurations
* Version control with Git
* Multi-cloud support
* Consistent environments
* Easy rollback through code changes
* Scalable infrastructure management
* Reduced human errors
* Better collaboration
* Infrastructure documentation through code

---

# 15. Limitations of Terraform

* Learning curve for beginners.
* Incorrect code can create, modify, or destroy resources unintentionally.
* State file management is critical.
* Provisioners are limited and not intended for full configuration management.
* Not every cloud feature is available immediately after a provider release.

---

# 16. Key Terms to Remember

| Term           | Meaning                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------- |
| Infrastructure | Servers, databases, networking, storage, and other resources needed to run applications. |
| IaC            | Managing infrastructure by writing code instead of using a GUI.                          |
| Terraform      | HashiCorp's Infrastructure as Code tool.                                                 |
| HCL            | HashiCorp Configuration Language used to write Terraform code.                           |
| Provider       | Plugin that allows Terraform to communicate with a platform like AWS or Azure.           |
| Resource       | Any infrastructure object managed by Terraform (EC2, S3, VPC, etc.).                     |
| API            | Interface used by Terraform providers to communicate with cloud services.                |
| State          | A record of what infrastructure Terraform currently manages (covered in a later module). |

---

# Module 1 Summary

By completing this module, you should now understand:

* What infrastructure is and why applications depend on it.
* What Infrastructure as Code (IaC) means.
* The challenges of managing infrastructure manually.
* What Terraform is and how it addresses those challenges.
* The high-level Terraform architecture and workflow.
* The role of providers in communicating with cloud platforms.
* Common industry use cases and deployment patterns.
* The different Terraform editions and where they fit.
* Why Terraform has become a core tool in modern DevOps practices.

In the next module, you'll move from concepts to hands-on work by installing Terraform, configuring a cloud provider, and creating your first Terraform project.
