# AWS Integrated GRC Automation Platform

## Project Overview

This project demonstrates the design and implementation of an automated **Governance, Risk, and Compliance (GRC)** monitoring system using Amazon Web Services (AWS).

The solution leverages cloud-native services to enable **continuous compliance monitoring**, automate workflows, and provide a scalable and secure infrastructure for managing GRC processes.

---

## Objectives

* Design a cloud-based GRC architecture
* Automate compliance monitoring using serverless services
* Implement secure and scalable infrastructure
* Integrate multiple AWS services for end-to-end automation

---

## Architecture Components

The project is built using the following AWS services:

* **AWS CloudFormation** – Infrastructure as Code (IaC) for provisioning resources
* **Amazon VPC** – Secure and isolated network environment
* **Amazon RDS (MySQL)** – Structured data storage for compliance data
* **Amazon DynamoDB** – Stores controls, risks, and compliance status
* **Amazon S3** – Evidence and compliance report storage
* **AWS Lambda** – Serverless compute for compliance checks
* **Amazon EventBridge** – Scheduled automation trigger
* **Amazon CloudWatch** – Monitoring and logging

---

## Implementation Steps

### 1. Infrastructure Deployment

* Deployed network stack using CloudFormation
* Created database stack including RDS, S3, and DynamoDB

### 2. Lambda Function Setup

* Developed Python-based Lambda function
* Tested successful execution with status response

### 3. IAM Configuration

* Created IAM role for Lambda
* Attached required policies for execution and service access

### 4. Automation Setup

* Configured EventBridge rule to trigger Lambda every 5 minutes
* Granted permission for EventBridge to invoke Lambda

### 5. Verification

* Verified Lambda execution
* Confirmed automation through EventBridge
* Validated logs in CloudWatch

## Workflow

1. EventBridge triggers Lambda periodically
2. Lambda performs compliance checks
3. Data is processed and stored/logged
4. CloudWatch captures execution logs

## Key Features

* Automated compliance monitoring
* Serverless architecture
* Scalable and secure design
* Infrastructure as Code (IaC) implementation
* Real-time logging and monitoring

## Results

* Successfully deployed end-to-end AWS GRC solution
* Achieved automation using serverless services
* Integrated multiple AWS services seamlessly
* Demonstrated practical implementation of cloud-based GRC

---

## Conclusion

This project showcases how AWS services can be used to build an automated GRC platform. By leveraging serverless computing and cloud-native tools, the system ensures continuous monitoring with minimal manual effort.

---

## Author

**Osizemhe Chinomso Ogbugh**
AWS GRC Capstone Project

---

