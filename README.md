# Scalable Web Application with ALB and Auto Scaling

**AWS Solutions Architect – Associate | Project 1 | EC2-based architecture**

> This repository is a **solution design**: architecture diagram, configuration values and a deployment and test plan. It does not contain application code or evidence of a live deployment.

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
17. [Testing](#testing)
18. [Troubleshooting](#troubleshooting)
19. [Cleanup](#cleanup)
20. [Learning Outcomes](#learning-outcomes)
21. [Future Enhancements](#future-enhancements)

---

## Project Statement

> Deploy a production-grade web application on AWS using EC2 instances inside a properly architected VPC with public and private subnets across two Availability Zones. Achieve high availability and scalability with ALB, ASG, and a CloudFront distribution for caching static assets. A Multi-AZ RDS instance serves as the database backend, with all compute in private subnets.

## Project Overview

High availability: the load balancer, EC2 instances, NAT Gateways and database are spread across two Availability Zones.

Scalability: the Auto Scaling group runs from 2 to 6 instances depending on the load.

Performance: CloudFront caches static files close to users.

Security: the EC2 instances and database are in private subnets, with WAF, TLS encryption and least-privilege IAM permissions.

Secure access: I use Session Manager to reach the instances, so there is no open SSH port and no bastion host.

Monitoring: a CloudWatch dashboard and alarms send email notifications through SNS.

## Solution Overview

A classic **three-tier architecture** behind a global edge layer:

| Tier | Components | Subnet type |
|---|---|---|
| Edge | Route 53, CloudFront, ACM | AWS global edge |
| Web / entry | ALB with WAF, NAT Gateways | Public |
| Application | EC2 instances in an Auto Scaling group | Private |
| Data | RDS for MySQL, Multi-AZ | Private, no internet route |

## Architecture Diagram

![Solution architecture](architecture.drawio.svg)

The SVG can be opened and edited in [draw.io](https://app.diagrams.net). Route tables, NACLs and the launch template are described below rather than drawn, to keep the diagram readable.

## How It Works

1. **DNS:** the user resolves `www.example.com`. A Route 53 alias record returns the CloudFront distribution.
2. **Edge:** the user connects to CloudFront over HTTPS. Cached `/static/*` objects are returned immediately.
3. **Origin:** on a cache miss or a dynamic request, CloudFront connects over HTTPS to the ALB (`origin.example.com`) and adds a secret header. WAF inspects the request at the ALB.
4. **Load balancing:** the ALB listener rule validates the header and forwards to a healthy EC2 instance in either AZ.
5. **Data:** the instance reads the database credentials from Secrets Manager and queries the RDS primary. RDS replicates synchronously to the standby in the other AZ.

Responses follow the same path back. Instances reach the internet only **outbound**, through the NAT Gateway in their own AZ.

## Key AWS Services

| Service | Role in this solution |
|---|---|
| Amazon VPC | Isolated network with subnets, route tables, Security Groups and NACLs |
| Amazon EC2 | Runs the web application |
| EC2 Auto Scaling | Keeps capacity healthy and matched to demand |
| Application Load Balancer | Layer 7 routing and health checks |
| AWS WAF | Filters common web attacks |
| Amazon CloudFront | CDN for static assets |
| Amazon RDS | Managed MySQL with automated failover |
| Amazon Route 53 | DNS alias records and health check |
| AWS Certificate Manager | TLS certificates |
| AWS Secrets Manager | Stores and rotates the database password |
| AWS Systems Manager | Shell access through Session Manager |
| Amazon CloudWatch and SNS | Metrics, dashboard, alarms and email |
| Amazon S3 | Log storage; also hosts Amazon Linux package repositories |
| AWS IAM | Instance role |

## Architecture Components

- **CloudFront:** the only intended public entry point. Static paths are cached; dynamic paths are not.
- **ALB:** internet-facing, in both public subnets.
- **Target group:** HTTP port 80, health check on `/health`.
- **Launch template:** defines AMI, instance type, instance profile, security group, user data and IMDSv2.
- **Auto Scaling group:** places instances in both private application subnets.
- **RDS:** one primary and one standby. The standby **does not serve reads or writes** until failover.
- **S3 Gateway Endpoint:** keeps S3 traffic off the NAT Gateways.

## Network Setup

**VPC:** `10.0.0.0/16`, DNS resolution and DNS hostnames enabled.

| Subnet | AZ A | AZ B | Default route |
|---|---|---|---|
| Public | 10.0.1.0/24 | 10.0.2.0/24 | Internet Gateway |
| Private application | 10.0.11.0/24 | 10.0.12.0/24 | NAT Gateway in the same AZ |
| Private database | 10.0.21.0/24 | 10.0.22.0/24 | None (local only) |

**Route tables**

| Route table | Routes |
|---|---|
| public-rt (both public subnets) | local; `0.0.0.0/0` → IGW |
| app-rt-a | local; `0.0.0.0/0` → NAT A; S3 prefix list → Gateway Endpoint |
| app-rt-b | local; `0.0.0.0/0` → NAT B; S3 prefix list → Gateway Endpoint |
| db-rt (both DB subnets) | local only |

## Security Features

### Security Groups (stateful)

| Group | Inbound | Outbound |
|---|---|---|
| alb-sg | 443 from the CloudFront origin-facing managed prefix list | 80 to app-sg |
| app-sg | 80 from alb-sg | 3306 to db-sg; 80 and 443 to `0.0.0.0/0` |
| db-sg | 3306 from app-sg | No rules needed |

### Network ACLs (stateless, so return ports are explicit)

| NACL | Inbound allow | Outbound allow |
|---|---|---|
| Public | 443 from `0.0.0.0/0`; 80 from the VPC; 1024–65535 from `0.0.0.0/0` | 80 and 443 to `0.0.0.0/0`; 1024–65535 to `0.0.0.0/0` |
| Application | 80 from public subnets; 1024–65535 from `0.0.0.0/0` | 80 and 443 to `0.0.0.0/0`; 3306 to DB subnets; 1024–65535 to public subnets |
| Database | 3306 from application subnets | 1024–65535 to application subnets |

### WAF Web ACL (regional, on the ALB)

| Rule | Purpose |
|---|---|
| AWSManagedRulesCommonRuleSet | Common attacks, including cross-site scripting |
| AWSManagedRulesKnownBadInputsRuleSet | Known exploit patterns |
| AWSManagedRulesSQLiRuleSet | SQL injection |
| Rate-based rule on `X-Forwarded-For` | Limits request floods per client, for example 2,000 per 5 minutes |

WAF helps with **part** of the OWASP Top 10. Risks such as broken access control and insecure design must be handled in the application.

### Other controls

- **Origin protection:** prefix list plus the `X-Origin-Verify` header. The listener's default action returns 403.
- **Encryption in transit:** HTTPS from user to CloudFront and from CloudFront to ALB; TLS from EC2 to RDS. ALB to EC2 is HTTP inside the VPC.
- **Encryption at rest:** EBS, RDS and S3.
- **IAM role:** `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`, and `secretsmanager:GetSecretValue` on the database secret only.
- **Instance hardening:** IMDSv2 required, no public IP, no key pair, no port 22.

## Scaling Behavior

| Setting | Value |
|---|---|
| Minimum / desired / maximum | 2 / 2 / 6 |
| Health check type | EC2 and ELB |
| Health check grace period | 300 seconds |
| Default instance warmup | 180 seconds (tune after measuring boot time) |
| Detailed monitoring | Enabled (1-minute metrics) |

**Target tracking policies** (scale out and in)

- Average CPU utilization: target **50%**.
- `ALBRequestCountPerTarget`: target **1,000** requests per target per minute (tune with load testing).

**Step scaling policy** (extra scale-out for sharp spikes), alarm on average CPU ≥ 75%:

| CPU | Action |
|---|---|
| 75% to below 85% | Add 1 instance |
| 85% and above | Add 2 instances |

When policies ask for different capacities, Auto Scaling uses the one that gives the largest capacity. Scale-in is left to target tracking. The ALB deregistration delay (60 seconds) lets in-flight requests finish.

## High Availability and Failure Scenarios

| Failure | Expected response |
|---|---|
| One instance fails | ALB stops routing to it; ASG replaces it |
| One AZ fails | The other AZ serves traffic; ASG launches replacements there |
| RDS primary fails | Automatic failover to the standby, typically 60–120 seconds, same endpoint |
| NAT Gateway AZ fails | The other AZ keeps its own outbound path |

With only two instances, losing an AZ temporarily halves capacity. Use a minimum of 4 if full capacity must survive an AZ failure.

`/health` deliberately **does not query the database**. Otherwise a short database failover would mark every instance unhealthy and trigger mass replacement.

## Configuration

| Resource | Setting |
|---|---|
| AMI / type | Amazon Linux 2023, `t3.micro` |
| Root volume | 8 GB gp3, encrypted |
| ALB listener | HTTPS 443, ACM certificate for `*.example.com` |
| Listener rule, priority 10 | If `X-Origin-Verify` matches → forward to `app-tg` |
| Listener default | Fixed response 403 |
| Health check | `/health`, interval 30 s, timeout 5 s, healthy 3, unhealthy 2, code 200 |
| CloudFront `/static/*` | `CachingOptimized`, compression on |
| CloudFront default (`*`) | `CachingDisabled` + `AllViewer` origin request policy, all HTTP methods |
| CloudFront viewer | Redirect HTTP to HTTPS; certificate in **us-east-1** |
| RDS | MySQL 8.4, `db.t4g.micro`, Multi-AZ DB **instance**, 20 GB gp3, private, 7-day backups, deletion protection |
| DB password | Managed by RDS in Secrets Manager; the app re-reads it after rotation |
| Route 53 | `www` alias → CloudFront; `origin` alias → ALB (evaluate target health) |
| Route 53 health check | HTTPS `www.example.com/health` |

<details>
<summary>Sample user data for testing the infrastructure</summary>

```bash
#!/bin/bash
dnf install -y nginx amazon-cloudwatch-agent
mkdir -p /usr/share/nginx/html/static
echo "OK" > /usr/share/nginx/html/health
echo "Served by $(hostname)" > /usr/share/nginx/html/index.html
echo "static asset" > /usr/share/nginx/html/static/test.txt
systemctl enable --now nginx
```

This serves test pages only; it does not connect to the database. The CloudWatch agent still needs a configuration file to publish memory and disk metrics.
</details>

## Monitoring and Alerts

**Dashboard:** request count, response time, 4xx/5xx, healthy hosts, ASG capacity, CPU, memory, RDS connections and storage, CloudFront cache hit rate.

| Alarm | Condition | Region |
|---|---|---|
| Unhealthy targets | `UnHealthyHostCount` ≥ 1 for 3 minutes | eu-central-1 |
| Application errors | `HTTPCode_Target_5XX_Count` > 10 in 5 minutes | eu-central-1 |
| Slow responses | `TargetResponseTime` p95 > 1 s for 5 minutes | eu-central-1 |
| Capacity limit | `GroupInServiceInstances` ≥ 6 (enable group metrics) | eu-central-1 |
| Database CPU | > 80% for 10 minutes | eu-central-1 |
| Database storage | `FreeStorageSpace` < 2 GB | eu-central-1 |
| Site down | Route 53 `HealthCheckStatus` < 1 | us-east-1 |
| Edge errors | CloudFront `5xxErrorRate` > 5% | us-east-1 |

Alarms notify an **SNS topic in the same Region**, so two topics are needed, each with a confirmed email subscription. Also enable ASG launch and terminate notifications, VPC Flow Logs, ALB access logs, WAF logs and CloudTrail.

## Cost Optimization

Rough monthly estimate for 24/7 operation in Frankfurt, before traffic charges. **Verify with the [AWS Pricing Calculator](https://calculator.aws).**

| Item | Approx. USD/month |
|---|---|
| 2 × NAT Gateway | 75 |
| RDS Multi-AZ (db.t4g.micro + storage) | 35 |
| ALB (base + light usage) | 25 |
| 2 × t3.micro + EBS | 20 |
| Public IPv4 addresses (about 4) | 15 |
| WAF, secret, alarms, health check, logs | 15 |
| **Total** | **about 185** |

Ways to reduce it:

- **Lab only:** one NAT Gateway and Single-AZ RDS (this gives up high availability).
- Compute Savings Plans and RDS Reserved Instances for steady workloads.
- Scheduled scaling for predictable off-hours.
- Evaluate Graviton (`t4g`) instances if the application supports ARM.
- S3 lifecycle rules and CloudWatch log retention limits.
- AWS Budgets alerts and resource tags.

## Design Decisions and Trade-offs

| Decision | Reason |
|---|---|
| Route 53 alias points to **CloudFront**, not directly to the ALB | A direct record would bypass the CDN. CloudFront uses the ALB alias `origin.example.com` |
| WAF on the ALB | Matches the project requirement. Cached responses are not inspected, and `X-Forwarded-For` rate limiting can be spoofed. A CloudFront-scope Web ACL is the stronger production option |
| Two NAT Gateways | No cross-AZ dependency, at higher cost |
| Separate DB subnets | The data tier has no internet route |
| Session Manager instead of a bastion | No inbound ports or SSH keys; access is controlled by IAM |
| Static files served by EC2 and cached by CloudFront | Meets the requirement simply; S3 origin is a later improvement |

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

**No domain?** For a lab, use the CloudFront default domain with an HTTP listener on port 80 (allow port 80 in alb-sg and the public NACL instead of 443). This removes encryption between CloudFront and the ALB, so do not use it in production.

## Testing

These are the planned tests and expected results.

| Test | How | Expected result |
|---|---|---|
| End to end | Open `https://www.example.com` | Page loads; refreshes show different instances |
| Caching | Request `/static/test.txt` twice | `X-Cache: Hit from cloudfront` on the second |
| Origin protection | Call the ALB directly from the internet | Connection times out |
| WAF | Send a test string such as `?q=<script>alert(1)</script>` | 403 |
| Private access | Start a Session Manager session | Shell opens without SSH |
| Database path | From an instance, connect to the RDS endpoint over TLS | Connection succeeds |
| Scale out | Run `stress-ng` on instances, or load test | Desired capacity increases |
| Scale in | Stop the load | Capacity returns to 2 (this takes several minutes or more) |
| Self-healing | Terminate one instance | A replacement becomes healthy |
| DB failover | Reboot RDS **with failover** | Brief interruption, then recovery |
| Alerts | Stop nginx on one instance | Unhealthy alarm email, then replacement. If replacement is faster than 3 minutes, check the ASG notification instead |

## Troubleshooting

| Symptom | Likely causes | Check |
|---|---|---|
| Targets unhealthy | nginx stopped, wrong path, SG or NACL blocks port 80 | Target health reason, `systemctl status nginx` |
| ALB 502 | Application closed or sent an invalid response | nginx logs, ALB access logs |
| ALB 503 | No registered targets | ASG activity history, target group attachment |
| ALB 504 | Application too slow, often waiting on the database | app-sg → db-sg rules, slow queries |
| CloudFront 502 | Certificate does not match the origin, or TLS failure | Certificate names, origin protocol |
| CloudFront 504 | ALB unreachable | Prefix list in alb-sg, public NACL |
| 403 on all requests | Header value mismatch or WAF block | Listener rule, WAF sampled requests |
| Instance missing in Session Manager | No role, no outbound 443, agent stopped | Instance profile, NAT route |
| Instances keep being replaced | Grace period too short or user data failing | `/var/log/cloud-init-output.log` |
| No scaling | Maximum reached or alarm lacks data | Policies, detailed monitoring |
| No alert emails | Subscription not confirmed | SNS subscription status |

## Cleanup

To stop charges, delete in this order: Route 53 records and health check → disable and delete CloudFront → ASG and launch template → WAF association and Web ACL → ALB and target group → RDS (turn off deletion protection; decide on a final snapshot) → NAT Gateways → release Elastic IPs → endpoint and VPC → alarms, SNS, secrets, logs, S3 bucket and certificates.

## Learning Outcomes

- Design VPCs with correct subnet, route table and NAT Gateway configurations.
- Build highly available architectures across multiple Availability Zones.
- Configure ALB listener rules and target group health checks.
- Implement Auto Scaling with target tracking and step scaling policies.
- Secure applications with WAF, Security Groups and private subnets.
- Use Session Manager as a bastion-free access method.

## Future Enhancements

- S3 origin with Origin Access Control for static assets.
- CloudFront VPC origins with an internal ALB.
- Infrastructure as Code with CloudFormation or Terraform.
- CI/CD with ASG instance refresh.
- ElastiCache for sessions and query caching, and RDS Proxy for connection pooling.
