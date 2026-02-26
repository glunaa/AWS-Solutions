# ☁️ AWS Solutions

> A structured reference of core AWS services, real-world architecture patterns, and cloud deployment use cases. Built as a practical study companion for the AWS Cloud Practitioner certification and beyond.

---

## 📁 Contents

| Section | Description |
|--------|-------------|
| [Core Services](#core-services) | Overview of foundational AWS services |
| [Architecture Patterns](#architecture-patterns) | Common real-world cloud architectures |
| [IAM & Security](#iam--security) | Identity, access management, and security best practices |
| [Pricing & Support](#pricing--support) | Cost management and support tiers |
| [Resources](#resources) | Study tools and references |

---

## Core Services

### 🖥️ Compute

| Service | What It Does | Common Use Case |
|---------|-------------|-----------------|
| **EC2** (Elastic Compute Cloud) | Virtual servers in the cloud | Host a web app, run a backend API |
| **Lambda** | Run code without managing servers (serverless) | Image processing triggers, REST APIs |
| **Elastic Beanstalk** | Deploy & scale web apps automatically | Quick app deployment without managing infrastructure |
| **ECS** (Elastic Container Service) | Run Docker containers | Microservices, containerized workloads |
| **Lightsail** | Simplified VPS for small projects | Blogs, small websites, dev environments |

---

### 🗄️ Storage

| Service | What It Does | Common Use Case |
|---------|-------------|-----------------|
| **S3** (Simple Storage Service) | Object storage — store any file type | Static website hosting, backups, media files |
| **EBS** (Elastic Block Store) | Block storage attached to EC2 | Database storage, boot volumes |
| **EFS** (Elastic File System) | Shared file storage across multiple EC2s | Shared content between instances |
| **Glacier / S3 Glacier** | Long-term archival storage | Compliance archives, old backups |
| **Storage Gateway** | Bridge between on-prem and AWS storage | Hybrid cloud storage |

---

### 🌐 Networking

| Service | What It Does | Common Use Case |
|---------|-------------|-----------------|
| **VPC** (Virtual Private Cloud) | Your own isolated network in AWS | Segment resources, control traffic flow |
| **Route 53** | DNS and domain management | Point domain to your EC2 or load balancer |
| **CloudFront** | CDN — deliver content fast globally | Speed up a website with edge caching |
| **ELB** (Elastic Load Balancer) | Distribute traffic across multiple instances | High availability web apps |
| **API Gateway** | Create and manage REST/HTTP APIs | Frontend for Lambda functions |
| **Direct Connect** | Dedicated network link from on-prem to AWS | Secure, low-latency hybrid connectivity |

---

### 🗃️ Databases

| Service | What It Does | Common Use Case |
|---------|-------------|-----------------|
| **RDS** (Relational Database Service) | Managed SQL databases (MySQL, PostgreSQL, etc.) | Web app backends, e-commerce |
| **DynamoDB** | Serverless NoSQL key-value database | Real-time apps, gaming leaderboards |
| **ElastiCache** | In-memory caching (Redis / Memcached) | Session storage, speeding up DB queries |
| **Redshift** | Data warehousing for analytics | Business intelligence, large dataset queries |
| **Aurora** | High-performance managed MySQL/PostgreSQL | High-traffic applications needing reliability |

---

### 🔐 Security & Identity

| Service | What It Does | Common Use Case |
|---------|-------------|-----------------|
| **IAM** (Identity & Access Management) | Manage users, roles, and permissions | Control who can access what in AWS |
| **KMS** (Key Management Service) | Create and manage encryption keys | Encrypt S3 buckets, RDS databases |
| **WAF** (Web Application Firewall) | Filter malicious web traffic | Protect apps from SQL injection, XSS |
| **Shield** | DDoS protection | Protect public-facing applications |
| **GuardDuty** | Threat detection and monitoring | Detect unusual activity in your account |
| **CloudTrail** | Log all API calls and user activity | Auditing, compliance, troubleshooting |

---

### 📊 Monitoring & Management

| Service | What It Does | Common Use Case |
|---------|-------------|-----------------|
| **CloudWatch** | Metrics, logs, and alarms | Monitor EC2 CPU, set billing alerts |
| **CloudFormation** | Infrastructure as Code (IaC) | Deploy entire environments from templates |
| **Config** | Track resource configuration changes | Compliance auditing |
| **Trusted Advisor** | Best practice recommendations | Cost optimization, security checks |
| **Systems Manager** | Manage EC2 instances at scale | Patch management, remote commands |

---

## Architecture Patterns

### Pattern 1 — Static Website on S3 + CloudFront

```
User → CloudFront (CDN) → S3 Bucket (HTML/CSS/JS)
```

**Services:** S3, CloudFront, Route 53  
**Why:** Serverless, globally fast, extremely cheap  
**Steps:**
1. Upload static files to an S3 bucket
2. Enable static website hosting on the bucket
3. Create a CloudFront distribution pointing to the S3 bucket
4. Point your domain in Route 53 to the CloudFront distribution

---

### Pattern 2 — Scalable Web Application

```
User → Route 53 → CloudFront → ELB → EC2 (Auto Scaling Group)
                                          ↓
                                        RDS (Multi-AZ)
```

**Services:** EC2, ELB, Auto Scaling, RDS, Route 53, CloudFront  
**Why:** Handles traffic spikes automatically, database is highly available  
**Key concepts:**
- **Auto Scaling Group** adds/removes EC2 instances based on load
- **Multi-AZ RDS** keeps a standby database in another Availability Zone for failover

---

### Pattern 3 — Serverless API

```
User → API Gateway → Lambda → DynamoDB
```

**Services:** API Gateway, Lambda, DynamoDB  
**Why:** No servers to manage, pay only for what you use, scales automatically  
**Steps:**
1. Write your function logic in Lambda (Node.js, Python, etc.)
2. Create an API Gateway endpoint that triggers the Lambda
3. Lambda reads/writes to DynamoDB

---

### Pattern 4 — Hybrid Cloud (On-Prem + AWS)

```
On-Premises Network ←→ Direct Connect / VPN ←→ VPC
                                                  ↓
                                           EC2 / RDS / S3
```

**Services:** VPC, Direct Connect, VPN Gateway, Storage Gateway  
**Why:** Gradually migrate to cloud while keeping existing infrastructure  
**Use case:** Enterprise with existing data center that needs cloud burst capacity

---

## IAM & Security

### Core IAM Concepts

| Term | Description |
|------|-------------|
| **User** | An individual identity with credentials |
| **Group** | Collection of users sharing the same permissions |
| **Role** | Temporary permissions assumed by a service or user |
| **Policy** | JSON document defining what actions are allowed/denied |

### IAM Best Practices

- ✅ Never use the **root account** for daily tasks — create an admin IAM user instead
- ✅ Enable **MFA** (Multi-Factor Authentication) on all accounts
- ✅ Follow the **principle of least privilege** — give only the permissions needed
- ✅ Use **IAM Roles** for EC2 instances instead of embedding access keys
- ✅ Rotate access keys regularly
- ✅ Use **IAM Groups** to manage permissions at scale

### Example Policy — S3 Read Only

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
```

---

## Pricing & Support

### How AWS Pricing Works

| Model | Description |
|-------|-------------|
| **Pay-as-you-go** | Only pay for what you use, no upfront cost |
| **Reserved Instances** | Commit to 1 or 3 years for up to 72% discount |
| **Spot Instances** | Bid for unused EC2 capacity — up to 90% cheaper, can be interrupted |
| **Free Tier** | 12 months of limited free usage for new accounts |

### Support Plans

| Plan | Best For | Notable Features |
|------|----------|-----------------|
| **Basic** | Everyone (free) | Documentation, forums, Trusted Advisor (7 checks) |
| **Developer** | Testing & dev | Email support, 1 contact |
| **Business** | Production workloads | 24/7 phone & chat, full Trusted Advisor |
| **Enterprise** | Mission-critical | Technical Account Manager (TAM), 15min response |

### Cost Management Tools

- **AWS Cost Explorer** — visualize and forecast your spending
- **AWS Budgets** — set alerts when costs exceed a threshold
- **Pricing Calculator** — estimate costs before deploying at [calculator.aws](https://calculator.aws)

---

## Resources

- 📘 [AWS Cloud Practitioner Exam Guide](https://aws.amazon.com/certification/certified-cloud-practitioner/)
- 🎓 [AWS Skill Builder — Free Training](https://skillbuilder.aws)
- 🛠️ [AWS Free Tier](https://aws.amazon.com/free/) — hands-on practice at no cost
- 📖 [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- 🧪 [AWS Architecture Center](https://aws.amazon.com/architecture/) — reference architectures

---

<sub>Part of the <a href="https://github.com/glunaa">@glunaa</a> GitHub portfolio · Updated regularly as I progress through AWS CCP prep.</sub>
