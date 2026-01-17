AWS CloudFormation – Complete Application Stack (HTTPS + ALB + ASG)
Overview

This repository contains a production-style AWS infrastructure built using CloudFormation, provisioning a complete application stack with:

VPC and subnet design
Application Load Balancer with HTTPS
Auto Scaling Group
ACM-managed TLS certificate
Route53 DNS integration

The project focuses on AWS-native infrastructure behavior, explicit dependencies, and service integrations that are often abstracted away by higher-level tools.

Architecture Components
Networking

Custom VPC (10.0.0.0/16)
2 public subnets (multi-AZ)
2 private subnets
Internet Gateway
Separate public and private route tables
Security
ALB Security Group allowing HTTP/HTTP
Instance Security Group allowing traffic only from ALB
Explicit inbound/outbound rules
Load Balancing & TLS
Internet-facing Application Load Balancer
HTTP → HTTPS redirect
HTTPS listener using an existing ACM wildcard certificate (*.ichith.it)
Target Group with health checks
Compute
EC2 Launch Template
Auto Scaling Group (min 1, max 3)
User data bootstrapping Apache and static web content
DNS
Route53 Alias A record
DNS points directly to ALB using CanonicalHostedZoneID

Traffic Flow

User accesses https://yaml.ichith.it
Route53 resolves to the ALB
ALB:
Redirects HTTP → HTTPS
Terminates TLS using ACM
Traffic is forwarded to EC2 instances via Target Group
Instances serve the application via Apache

Key AWS-Specific Learnings

HTTPS listeners require the Certificates property, not CertificateArn
ACM certificates must exist in the same region as the ALB
CloudFormation cannot dynamically select certificates by domain
Route53 Alias records require AWS-managed Hosted Zone IDs
CloudFormation enforces strict dependency ordering

Region & Prerequisites

Region: us-east-1
Existing ACM certificate
Existing Route53 hosted zone (ichith.it)
No NAT Gateway (private subnets are isolated)

Why CloudFormation?

This project intentionally uses CloudFormation to demonstrate:
Native AWS dependency management
Explicit listener and certificate configuration
Service-level constraints and failure modes
AWS-managed lifecycle and rollback behavior

A Terraform-based three-tier architecture is maintained separately for comparison.

Output

After successful stack creation, the application is accessible at:
https://yaml.ichith.it

Author
ichith