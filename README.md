🚀 AWS Infrastructure using CDK (Python)
📌 Project Overview

This project demonstrates how to provision cloud infrastructure using AWS CDK (Cloud Development Kit) with Python.

The goal is to define infrastructure as code (IaC) and automate the creation of cloud resources instead of manually configuring them in the AWS console.

🧠 What is CDK?

AWS CDK allows developers to define cloud infrastructure using programming languages like Python.

It internally converts the code into AWS CloudFormation templates and deploys the resources.

🏗️ Architecture
CDK (Python Code)
        ↓
CloudFormation (Generated)
        ↓
AWS Resources
   ├── VPC
   ├── EC2 Instance
   └── S3 Bucket
⚙️ Technologies Used
Python
AWS CDK
Amazon Web Services
AWS CLI
CloudFormation
🚀 Step-by-Step Implementation
1️⃣ Install Required Tools
Install Node.js
Install AWS CDK:
npm install -g aws-cdk
Install AWS CLI
2️⃣ Configure AWS Credentials
aws configure

Provide:

Access Key
Secret Key
Region (ap-south-1)
3️⃣ Initialize CDK Project
cdk init app --language python
4️⃣ Setup Python Environment
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
5️⃣ Define Infrastructure

File:

cdk_project/cdk_project_stack.py

Resources created:

VPC (network layer)
EC2 instance (compute)
S3 bucket (storage)
6️⃣ Synthesize CloudFormation Template
cdk synth
7️⃣ Bootstrap Environment
cdk bootstrap
8️⃣ Deploy Infrastructure
cdk deploy
❌ Issue Faced During Deployment
🔴 Error
AccessDeniedException: explicit deny in a service control policy
🧠 Root Cause

The AWS account used for deployment is part of an AWS Organization with Service Control Policies (SCPs).

These policies restrict certain actions such as:

Accessing SSM Parameter Store
Creating CDK bootstrap roles
Deploying CloudFormation stacks

Even with Administrator permissions, these restrictions cannot be bypassed.

✅ Resolution / Workaround
Identified that the issue is due to organization-level restrictions
Recommended solution:
Use a personal AWS account without SCP restrictions
💡 Key Learnings
Understanding of Infrastructure as Code (IaC)
Hands-on experience with AWS CDK (Python)
Learned how CDK converts code into CloudFormation
Debugged real-world AWS permission issues
Gained knowledge of IAM and Service Control Policies (SCP)
📌 Future Improvements
Deploy using personal AWS account
Add security groups (SSH/HTTP)
Output EC2 public IP
Integrate CDK with CI/CD pipeline
Add Load Balancer and Auto Scaling
🎯 Conclusion

This project demonstrates how to automate AWS infrastructure provisioning using CDK. Although deployment was restricted due to organizational policies, the implementation and debugging process provided valuable real-world DevOps experience.
