# ☁️ AWS Cloud Infrastructure Projects

> A comprehensive collection of hands-on AWS projects demonstrating cloud infrastructure deployment, management, and optimization best practices.

---

## 🎯 Project Overview

This repository showcases **real-world AWS implementations** covering the fundamental building blocks of cloud infrastructure. Each project documents practical, production-ready configurations with step-by-step implementations that demonstrate proficiency in AWS core services.

### 🌟 What You'll Find Here

Five meticulously documented projects that cover:
- **Compute & Storage**: EC2 instance provisioning with persistent EBS storage
- **Object Storage**: S3 bucket configuration with intelligent lifecycle management
- **Web Hosting**: Production-ready Apache web server deployment
- **Networking**: Secure VPC architecture with proper segmentation
- **Business Continuity**: Snapshot-based backup and disaster recovery strategies

---

## 📋 Projects Catalog

### 1️⃣ AWS EC2, EBS & S3 - Complete Infrastructure Setup

**Objective**: End-to-end cloud infrastructure deployment covering compute, block storage, and object storage.

#### 🔧 Implementation Highlights
- Provisioned EC2 instances for application hosting
- Configured EBS volumes with formatting, mounting, and snapshot management
- Deployed S3 buckets with security policies and versioning
- Implemented automated backup strategies

#### 💡 Skills Demonstrated
```
✓ Cloud Resource Provisioning    ✓ Volume Management
✓ Object Storage Configuration   ✓ Security Policies
✓ Lifecycle Automation           ✓ Data Persistence
```

**📄 [View Detailed Documentation →](./01-AWS-EC2-EBS-S3-Project.pdf)**

---

### 2️⃣ EC2 Web Server Configuration

**Objective**: Deploy a production-ready web server on AWS infrastructure.

#### 🔧 Implementation Highlights
- Launched and configured Amazon Linux EC2 instance
- Installed and hardened Apache HTTP Server
- Deployed sample web application
- Configured security groups for HTTP/HTTPS traffic management
- Validated public accessibility and performance

#### 💡 Skills Demonstrated
```
✓ Web Server Deployment          ✓ Linux System Administration
✓ Security Group Management      ✓ Website Hosting
✓ Public IP Configuration        ✓ Traffic Management
```

**📄 [View Detailed Documentation →](./02-EC2-Web-Server-Configuration.pdf)**

---

### 3️⃣ AWS S3 Lifecycle Management

**Objective**: Implement intelligent data lifecycle policies for cost optimization.

#### 🔧 Implementation Highlights
- Created S3 buckets with structured data organization
- Configured automated storage class transitions (Standard → Glacier)
- Implemented object expiration policies for data cleanup
- Applied granular IAM and bucket policies for security
- Monitored lifecycle transitions and cost savings

#### 💡 Skills Demonstrated
```
✓ Automated Data Management      ✓ Cost Optimization
✓ Storage Class Transitions      ✓ Lifecycle Rules
✓ Access Control Policies        ✓ Compliance & Governance
```

**📄 [View Detailed Documentation →](./03-S3-Lifecycle-Management.pdf)**

---

### 4️⃣ AWS VPC Networking Foundations

**Objective**: Design and implement secure, scalable virtual network architecture.

#### 🔧 Implementation Highlights
- Architected custom VPC with public and private subnets
- Configured Internet Gateways and NAT Gateways for connectivity
- Designed route tables for traffic flow control
- Implemented multi-layer security with Security Groups and NACLs
- Established network segmentation best practices

#### 💡 Skills Demonstrated
```
✓ VPC Architecture Design        ✓ Network Segmentation
✓ Routing & Gateway Config       ✓ Security Group Rules
✓ Public/Private Subnet Design   ✓ Traffic Control
```

**📄 [View Detailed Documentation →](./04-VPC-Networking-Foundations.pdf)**

---

### 5️⃣ EC2 & EBS Snapshot + Elastic IP Management

**Objective**: Implement comprehensive backup, recovery, and IP management strategies.

#### 🔧 Implementation Highlights
- Created automated EBS volume snapshots for data protection
- Performed disaster recovery drills with volume restoration
- Managed Elastic IP allocation and association
- Tested failover scenarios and recovery procedures
- Documented RTO/RPO strategies

#### 💡 Skills Demonstrated
```
✓ Backup & Recovery              ✓ Snapshot Management
✓ Disaster Recovery Planning     ✓ Elastic IP Handling
✓ Business Continuity            ✓ Data Protection
```

**📄 [View Detailed Documentation →](./05-Snapshot-ElasticIP-Management.pdf)**

---

## 🛠️ Technologies & Tools

<table>
<tr>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" width="60" height="60" alt="AWS"/><br>
<b>AWS Cloud</b>
</td>
<td align="center" width="25%">
<img src="https://cdn.worldvectorlogo.com/logos/amazon-ec2.svg" width="60" height="60" alt="EC2"/><br>
<b>EC2</b>
</td>
<td align="center" width="25%">
<img src="https://cdn.worldvectorlogo.com/logos/aws-s3.svg" width="60" height="60" alt="S3"/><br>
<b>S3</b>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" width="60" height="60" alt="Linux"/><br>
<b>Linux</b>
</td>
</tr>
</table>

**Core AWS Services**: EC2 | EBS | S3 | VPC | IAM | CloudWatch  
**Operating Systems**: Amazon Linux 2 | Ubuntu Server  
**Web Technologies**: Apache HTTP Server  
**Infrastructure Skills**: Networking | Security | Backup & Recovery | Cost Optimization

---

## 📚 Learning Outcomes

Through these projects, I've gained hands-on experience in:

| Domain | Competencies |
|--------|-------------|
| **Compute** | EC2 provisioning, instance types, security groups, Elastic IPs |
| **Storage** | EBS volume management, S3 bucket policies, lifecycle automation, snapshots |
| **Networking** | VPC design, subnet configuration, routing, NAT/IGW setup |
| **Security** | IAM policies, security groups, NACLs, encryption, access control |
| **Operations** | Monitoring, backup strategies, disaster recovery, cost optimization |
| **Best Practices** | Infrastructure as code concepts, documentation, scalability design |

---

## 🚀 Getting Started

Each project folder contains comprehensive PDF documentation with:

- **Architecture diagrams** explaining the infrastructure design
- **Step-by-step instructions** for implementation
- **Screenshots** validating each configuration
- **Best practices** and troubleshooting tips
- **Cost considerations** and optimization strategies

### Prerequisites

- AWS Account (Free Tier eligible)
- Basic understanding of cloud computing concepts
- Familiarity with Linux command line
- AWS CLI (optional but recommended)

### How to Use This Repository

1. **Clone this repository**
   ```bash
   git clone https://github.com/yourusername/aws-cloud-projects.git
   cd aws-cloud-projects
   ```

2. **Choose a project** based on your learning goals

3. **Follow the PDF documentation** for step-by-step implementation

4. **Experiment and customize** configurations to deepen understanding

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## ⭐ Acknowledgments

- AWS Documentation and Best Practices Guides
- Cloud Computing Community
- Open Source Contributors

---

<div align="center">

### 💭 "The cloud is not just a place to store data; it's a platform for innovation."

**If you find these projects helpful, please consider giving this repository a ⭐**

Made with ☕ and ☁️ | © 2025

</div>
