# ☁️ AWS Resource Listing Automation Script

A lightweight **Bash automation tool** to quickly list AWS resources across services and regions using the AWS CLI. This script improves visibility into cloud infrastructure and supports cost monitoring and operational audits.

# ⚙️ Technical Archeitecture Daigram
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c7ba47c2-59da-4ad3-a2b3-8ce34ceda99e" />

---

## 📌 Overview

Managing cloud resources manually can be time-consuming. This script automates retrieving active resources from your AWS account by service and region.

It helps developers, DevOps engineers, and cloud administrators to:

- Audit cloud usage  
- Monitor deployed infrastructure  
- Detect unused resources  
- Support cost optimization  

---

## ⚙️ Supported AWS Services

The script lists resources from:

- EC2 Instances  
- RDS Databases  
- S3 Buckets  
- CloudFront Distributions  
- VPCs  
- IAM Users  
- Route53 Hosted Zones  
- CloudWatch Alarms  
- CloudFormation Stacks  
- Lambda Functions  
- SNS Topics  
- SQS Queues  
- DynamoDB Tables  
- EBS Volumes  

---

## 🧰 Prerequisites

### 1️⃣ Install AWS CLI
```bash
aws --version

If not installed:
https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

aws configure

# 🚀 Usage
./aws_resource_list.sh <aws_region> <aws_service>

## 📥 Service Arguments

Use these service names:

| Service | Argument |
|--------|--------|
| EC2 | `ec2` |
| RDS | `rds` |
| S3 | `s3` |
| CloudFront | `cloudfront` |
| VPC | `vpc` |
| IAM | `iam` |
| Route53 | `route5` |
| CloudWatch | `cloudwatch` |
| CloudFormation | `cloudformation` |
| Lambda | `lambda` |
| SNS | `sns` |
| SQS | `sqs` |
| DynamoDB | `dynamodb` |
| EBS | `ebs` |

---

## 🛡️ Features

- AWS CLI dependency check  
- AWS configuration validation  
- Region-based filtering  
- Multi-service support  
- Error handling for invalid inputs  
- Lightweight and fast execution  

---

## 🧪 Example Output

```bash
Listing EC2 Instances in us-east-1
{
  "Reservations": [...]
}


## 💡 Use Cases

- Cloud resource auditing  
- Cost optimization reviews  
- Infrastructure monitoring  
- DevOps automation  
- Quick environment inspection  

---

## ⚠️ Error Handling

The script notifies you if:

- AWS CLI is not installed  
- AWS CLI is not configured  
- Invalid arguments are provided  

---

## 🔐 Security Note

This script uses your configured AWS credentials.

**Best practices:**

- Use IAM roles where possible  
- Avoid root credentials  
- Rotate access keys regularly  
