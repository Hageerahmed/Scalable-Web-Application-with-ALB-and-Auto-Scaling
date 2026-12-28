# Scalable Web Application with ALB and Auto Scaling

**AWS Solutions Architect – Associate | Project 1 | EC2-based architecture**

> This repository is a **solution design**: architecture diagram, configuration values and a deployment and test plan. 

## Table of Contents

1. [Project Statement](#project-statement)
2. [Project Overview](#project-overview)
3. [Solution Overview](#solution-overview)
4. [Architecture Diagram](#architecture-diagram)
5. [How It Works](#how-it-works)
6. [Key AWS Services](#key-aws-services)
7. [Architecture Components](#architecture-components)
8. [Network Setup](#network-setup)
9. [Security Features](#security-features)
10. [Scaling Behavior](#scaling-behavior)
11. [High Availability and Failure Scenarios](#high-availability-and-failure-scenarios)
12. [Configuration](#configuration)
13. [Monitoring and Alerts](#monitoring-and-alerts)
14. [Cost Optimization](#cost-optimization)
15. [Design Decisions and Trade-offs](#design-decisions-and-trade-offs)
16. [Deployment Process](#deployment-process)
17. [Testing the System](#testing-the-system)
18. [Troubleshooting](#troubleshooting)
19. [Cleanup](#cleanup)
    
---

## Project Statement

> Deploy a production-grade web application on AWS using EC2 instances inside a properly architected VPC with public and private subnets across two Availability Zones. Achieve high availability and scalability with ALB, ASG, and a CloudFront distribution for caching static assets. A Multi-AZ RDS instance serves as the database backend, with all compute in private subnets.

## Project Overview

**High availability** : the load balancer, EC2 instances, NAT Gateways and database are spread across two Availability Zones.

**Scalability** : the Auto Scaling group runs from 2 to 6 instances depending on the load.

**Performance** : CloudFront caches static files close to users.

**Security** : the EC2 instances and database are in private subnets, with WAF, TLS encryption and least-privilege IAM permissions.

**Secure access** : I use Session Manager to reach the instances, so there is no open SSH port and no bastion host.

**Monitoring** : a CloudWatch dashboard and alarms send email notifications through SNS.

## Solution Overview

A classic three-tier architecture behind a global edge layer.

**Edge:** Route 53, CloudFront and ACM, running on the AWS global edge network.

**Web / entry:** the Application Load Balancer with WAF, and the NAT Gateways, in public subnets.

**Application:** EC2 instances in an Auto Scaling group, in private subnets.

**Data:** RDS for MySQL with Multi-AZ, in private subnets with no internet route.

## Architecture Diagram

![Solution architecture](architecture.drawio.svg)

## How It Works

1. **DNS:** the user resolves `www.example.com`. A Route 53 alias record returns the CloudFront distribution.
2. **Edge:** the user connects to CloudFront over HTTPS. Cached `/static/*` objects are returned immediately.
3. **Origin:** on a cache miss or a dynamic request, CloudFront connects over HTTPS to the ALB (`origin.example.com`) and adds a secret header. WAF inspects the request at the ALB.
4. **Load balancing:** the ALB listener rule validates the header and forwards to a healthy EC2 instance in either AZ.
5. **Data:** the instance reads the database credentials from Secrets Manager and queries the RDS primary. RDS replicates synchronously to the standby in the other AZ.

Responses follow the same path back. Instances reach the internet only **outbound**, through the NAT Gateway in their own AZ.

## Key AWS Services

**Amazon VPC:** provides the isolated network for the application.

**Amazon EC2:** runs the web application.

**EC2 Auto Scaling:** matches the number of instances to demand and replaces unhealthy ones.

**Application Load Balancer:** routes HTTP requests at layer 7.

**AWS WAF:** filters common web attacks.

**Amazon CloudFront:** delivers content from locations close to users.

**Amazon RDS:** runs the MySQL database as a managed service.

**Amazon Route 53:** handles DNS and health checks.

**AWS Certificate Manager:** provides the TLS certificates.

**AWS Secrets Manager:** stores and rotates the database password.

**AWS Systems Manager:** gives shell access through Session Manager.

**Amazon CloudWatch and SNS:** collect metrics, raise alarms and send email notifications.

**Amazon S3:** stores logs and hosts the Amazon Linux package repositories.

**AWS IAM:** gives the instances permissions through a role.

## Architecture Components

**CloudFront distribution:** the only intended public entry point. It caches static paths and passes dynamic requests to the load balancer.

**Load balancer:** internet-facing and placed in both public subnets.

**Target group:** sends traffic to the instances on HTTP port 80 and checks `/health`.

**Launch template:** defines the AMI, instance type, instance role, security group, user data and IMDSv2.

**Auto Scaling group:** spreads the instances across both private application subnets.

**Database:** one primary and one standby in different zones. The standby serves no reads or writes until failover.

**S3 Gateway Endpoint:** keeps S3 traffic off the NAT Gateways.

## Network Setup

**VPC:** `10.0.0.0/16`, with DNS resolution and DNS hostnames enabled.

### Subnets

**Public subnets:** `10.0.1.0/24` in AZ A and `10.0.2.0/24` in AZ B. Their default route goes to the Internet Gateway.

**Private application subnets:** `10.0.11.0/24` in AZ A and `10.0.12.0/24` in AZ B. Their default route goes to the NAT Gateway in the same AZ.

**Private database subnets:** `10.0.21.0/24` in AZ A and `10.0.22.0/24` in AZ B. They have the local route only.

### Route Tables

**public-rt (both public subnets):** local, and `0.0.0.0/0` to the Internet Gateway.

**app-rt-a:** local, `0.0.0.0/0` to NAT A, and the S3 prefix list to the Gateway Endpoint.

**app-rt-b:** local, `0.0.0.0/0` to NAT B, and the S3 prefix list to the Gateway Endpoint.

**db-rt (both database subnets):** local only.

## Security Features

### Security Groups (stateful)

**alb-sg:** allows inbound 443 from the CloudFront origin-facing managed prefix list, and outbound 80 to app-sg.

**app-sg:** allows inbound 80 from alb-sg. Outbound, it allows 3306 to db-sg, and 80 and 443 to `0.0.0.0/0`.

**db-sg:** allows inbound 3306 from app-sg. It needs no outbound rules.

### Network ACLs (stateless, so return ports are explicit)

**Public NACL:** inbound, it allows 443 from `0.0.0.0/0`, 80 from the VPC and 1024-65535 from `0.0.0.0/0`. Outbound, it allows 80, 443 and 1024-65535 to `0.0.0.0/0`.

**Application NACL:** inbound, it allows 80 from the public subnets and 1024-65535 from `0.0.0.0/0`. Outbound, it allows 80 and 443 to `0.0.0.0/0`, 3306 to the database subnets and 1024-65535 to the public subnets.

**Database NACL:** inbound, it allows 3306 from the application subnets. Outbound, it allows 1024-65535 to the application subnets.

### WAF Web ACL (regional, on the ALB)

**AWSManagedRulesCommonRuleSet:** blocks common attacks, including cross-site scripting.

**AWSManagedRulesKnownBadInputsRuleSet:** blocks known exploit patterns.

**AWSManagedRulesSQLiRuleSet:** blocks SQL injection.

**Rate-based rule on `X-Forwarded-For`:** limits request floods per client, for example 2,000 requests per 5 minutes.

WAF helps with only part of the OWASP Top 10. Risks such as broken access control and insecure design must be handled in the application.

### Other Controls

**Origin protection:** the ALB accepts traffic from the CloudFront prefix list and checks the `X-Origin-Verify` header. The listener's default action returns 403.

**Encryption in transit:** HTTPS from the user to CloudFront and from CloudFront to the ALB, and TLS from EC2 to RDS. Traffic from the ALB to EC2 is HTTP inside the VPC.

**Encryption at rest:** EBS, RDS and S3 are encrypted.

**IAM role:** the instances have `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy` and `secretsmanager:GetSecretValue` on the database secret only.

**Instance hardening:** IMDSv2 is required, with no public IP, no key pair and no port 22.

## Scaling Behavior

**Group size:** minimum 2, desired 2 and maximum 6 instances.

**Health checks:** the group uses both EC2 and ELB health checks, with a 300 second grace period.

**Instance warmup:** 180 seconds by default. This should be tuned after measuring the boot time.

**Detailed monitoring:** enabled, so metrics arrive every minute.

### Target Tracking Policies (scale out and in)

**CPU:** keep average CPU utilization around 50%.

**Requests:** keep `ALBRequestCountPerTarget` around 1,000 requests per target per minute. This should be tuned with load testing.

### Step Scaling Policy (extra scale-out for sharp spikes)

This policy is triggered by an alarm when average CPU reaches 75% or more.

**CPU from 75% to below 85%:** add 1 instance.

**CPU at 85% or above:** add 2 instances.

When policies ask for different capacities, Auto Scaling uses the one that gives the largest capacity. Scale-in is left to target tracking. The ALB deregistration delay of 60 seconds lets in-flight requests finish.

## High Availability and Failure Scenarios

**One instance fails:** the ALB stops sending requests to it, and the Auto Scaling group replaces it.

**One Availability Zone fails:** the other zone keeps serving traffic, and the Auto Scaling group launches replacement instances there.

**RDS primary fails:** RDS automatically fails over to the standby, typically in 60-120 seconds, and the endpoint stays the same.

**The zone of one NAT Gateway fails:** the other zone still has its own outbound path through its NAT Gateway.

With only two instances, losing a zone halves the capacity for a while. A minimum of 4 is needed if full capacity must survive a zone failure.

The `/health` check does not query the database. Otherwise, a short database failover would mark every instance unhealthy and cause all of them to be replaced.

## Configuration

**AMI and instance type:** Amazon Linux 2023 on `t3.micro`.

**Root volume:** 8 GB gp3, encrypted.

**ALB listener:** HTTPS on port 443, with an ACM certificate for `*.example.com`.

**Listener rule (priority 10):** if the `X-Origin-Verify` header matches, forward the request to `app-tg`.

**Listener default action:** return a fixed 403 response.

**Health check:** path `/health` every 30 seconds with a 5 second timeout. 3 successes mean healthy, 2 failures mean unhealthy, and the expected code is 200.

**CloudFront `/static/*`:** uses the `CachingOptimized` policy with compression on.

**CloudFront default (`*`):** uses `CachingDisabled` and the `AllViewer` origin request policy, with all HTTP methods allowed.

**CloudFront viewer:** redirects HTTP to HTTPS, with the certificate in us-east-1.

**Database:** MySQL 8.4 on `db.t4g.micro`, Multi-AZ DB instance, 20 GB gp3, no public access, backups kept for 7 days and deletion protection on.

**Database password:** RDS manages it in Secrets Manager. The application reads it again after rotation.

**Route 53 records:** `www` is an alias to CloudFront, and `origin` is an alias to the ALB with target health evaluation.

**Route 53 health check:** HTTPS request to `www.example.com/health`.


## Monitoring and Alerts

**Dashboard:** request count, response time, 4xx/5xx errors, healthy hosts, ASG capacity, CPU, memory, RDS connections and storage, and CloudFront cache hit rate.

**Unhealthy targets (eu-central-1):** `UnHealthyHostCount` is 1 or more for 3 minutes.

**Application errors (eu-central-1):** `HTTPCode_Target_5XX_Count` is more than 10 in 5 minutes.

**Slow responses (eu-central-1):** p95 `TargetResponseTime` is above 1 second for 5 minutes.

**Capacity limit (eu-central-1):** `GroupInServiceInstances` reaches 6. Group metrics must be enabled.

**Database CPU (eu-central-1):** CPU is above 80% for 10 minutes.

**Database storage (eu-central-1):** `FreeStorageSpace` is below 2 GB.

**Site down (us-east-1):** the Route 53 `HealthCheckStatus` is below 1.

**Edge errors (us-east-1):** the CloudFront `5xxErrorRate` is above 5%.

**Notifications:** each alarm sends to an SNS topic in the same region, so two topics are needed, each with a confirmed email subscription.

**Logging:** I also enable ASG launch and terminate notifications, VPC Flow Logs, ALB access logs, WAF logs and CloudTrail.

## Cost Optimization

**Auto Scaling:** the group starts with 2 instances and adds more only when demand rises.

**S3 Gateway Endpoint:** S3 traffic avoids NAT Gateway data processing charges.

**Lab environments:** one NAT Gateway and a Single-AZ database cost less, but give up high availability.

**Steady workloads:** Savings Plans and Reserved Instances can reduce the cost.

## Design Decisions and Trade-offs

**Route 53 points to CloudFront, not directly to the ALB:** a direct record would bypass the CDN. CloudFront reaches the ALB through the alias `origin.example.com`.

**WAF is on the ALB:** this matches the project requirement. The trade-off is that cached responses are not inspected, and rate limiting based on `X-Forwarded-For` can be spoofed. A CloudFront-scope Web ACL is the stronger option for production.

**Two NAT Gateways:** neither zone depends on the other, but the cost is higher.

**Separate database subnets:** the data tier has no route to the internet.

**Session Manager instead of a bastion host:** there are no inbound ports or SSH keys, and access is controlled by IAM.

**Static files are served by EC2 and cached by CloudFront:** this meets the requirement in a simple way. An S3 origin is a possible later improvement.
## Deployment Process

**Prerequisites:** an AWS account, IAM permissions for the services above, and a domain with a Route 53 public hosted zone.

1. Create the VPC, six subnets, Internet Gateway, two NAT Gateways, route tables and S3 Gateway Endpoint.
2. Create Security Groups and NACLs.
3. Create the S3 log bucket and the EC2 IAM role.
4. Create the DB subnet group and the Multi-AZ RDS instance with a managed password.
5. Request ACM certificates: one in eu-central-1 (ALB), one in us-east-1 (CloudFront).
6. Create the target group, ALB, HTTPS listener and listener rules.
7. Create the launch template, then the Auto Scaling group and scaling policies.
8. Create the WAF Web ACL and associate it with the ALB.
9. Create the CloudFront distribution with the custom origin header and both behaviors.
10. Create the Route 53 records and health check.
11. Create SNS topics, alarms, dashboard and logging.


## Testing the System

* **Load Testing:** simulate high traffic to test that the Auto Scaling group scales out and back in.
* **Failure Testing:** remove instances and reboot the database with failover to test recovery.
* **Performance Testing:** measure response times under load and check CloudFront caching.
* **Security Testing:** verify that the ALB cannot be reached directly, WAF blocks malicious requests and Session Manager works without SSH.
  
## Troubleshooting

**Targets are unhealthy:** the web server may be stopped, the health check path may be wrong, or port 80 may be blocked. Check the target health reason, the security groups, the NACLs and the web server status.

**ALB returns 502:** the application closed the connection or sent an invalid response. Check the application logs and the ALB access logs.

**ALB returns 503:** there are no registered targets. Check the Auto Scaling activity history and that the target group is attached to the group.

**ALB returns 504:** the application is responding too slowly, often because it is waiting for the database. Check the rules between app-sg and db-sg, and look for slow queries.

**CloudFront returns 502:** the certificate does not match the origin, or the TLS connection failed. Check the certificate names and the origin protocol.

**CloudFront returns 504:** CloudFront cannot reach the ALB. Check the prefix list rule in alb-sg and the public NACL.

**Every request returns 403:** the secret header does not match, or WAF is blocking the request. Check the listener rule and the WAF sampled requests.

**An instance is missing from Session Manager:** it may have no IAM role, no outbound access on port 443, or a stopped agent. Check the instance profile and the NAT route.

**Instances keep being replaced:** the grace period is too short or the user data is failing. Check `/var/log/cloud-init-output.log`.

**The group does not scale:** it may have reached the maximum, or the alarm has no data. Check the scaling policies and detailed monitoring.

**No alert emails:** the subscription was not confirmed. Check its status in SNS.

## Cleanup

To stop charges, delete in this order: Route 53 records and health check → disable and delete CloudFront → ASG and launch template → WAF association and Web ACL → ALB and target group → RDS (turn off deletion protection; decide on a final snapshot) → NAT Gateways → release Elastic IPs → endpoint and VPC → alarms, SNS, secrets, logs, S3 bucket and certificates.

