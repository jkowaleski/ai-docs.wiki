# AWS Services Overview

## Compute

- **EC2** – Virtual servers in the cloud. The foundational compute service for running applications on demand.
- **Lambda** – Serverless compute that runs code in response to events without provisioning servers.
- **ECS / EKS** – Container orchestration services. ECS is AWS-native; EKS is managed Kubernetes.
- **Fargate** – Serverless compute engine for containers, removing the need to manage underlying EC2 instances.

## Storage

- **S3** – Object storage with virtually unlimited scalability. Used for backups, static assets, data lakes, and more.
- **EBS** – Block storage volumes attached to EC2 instances. Persistent storage for databases and file systems.
- **EFS** – Managed NFS file system shared across multiple EC2 instances.
- **S3 Glacier** – Low-cost archival storage for data that is infrequently accessed.

## Networking

- **VPC** – Isolated virtual network where you launch AWS resources with full control over IP ranges, subnets, and routing.
- **Route 53** – Scalable DNS and domain registration service with health checking and traffic routing.
- **CloudFront** – Global CDN that caches content at edge locations for low-latency delivery.
- **Elastic Load Balancing (ALB/NLB)** – Distributes incoming traffic across multiple targets for high availability.
- **Transit Gateway** – Central hub for connecting VPCs and on-premises networks at scale.

## Database

- **RDS** – Managed relational databases supporting MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server.
- **Aurora** – High-performance managed relational database compatible with MySQL and PostgreSQL.
- **DynamoDB** – Fully managed NoSQL key-value and document database with single-digit millisecond latency.
- **ElastiCache** – Managed in-memory caching with Redis or Memcached.

## Security & Identity

- **IAM** – Controls who can access what across your AWS environment through users, roles, and policies.
- **KMS** – Managed encryption key creation and control for data encryption at rest and in transit.
- **Secrets Manager** – Securely stores and rotates credentials, API keys, and other secrets.
- **GuardDuty** – Threat detection service that continuously monitors for malicious activity.
- **Security Hub** – Centralized security findings and compliance checks across accounts.
- **WAF** – Web application firewall that protects against common web exploits.

## Monitoring & Management

- **CloudWatch** – Monitoring and observability for logs, metrics, and alarms across AWS resources.
- **CloudTrail** – Records API calls and account activity for auditing and compliance.
- **Config** – Tracks resource configurations and evaluates them against compliance rules.
- **Systems Manager** – Operational hub for managing EC2 instances, patching, and running commands at scale.

## CI/CD & Developer Tools

- **CodePipeline** – Continuous delivery service for automating build, test, and deploy workflows.
- **CodeBuild** – Fully managed build service that compiles source code and runs tests.
- **CloudFormation** – Infrastructure as code service for provisioning AWS resources via templates.

## Messaging & Integration

- **SQS** – Fully managed message queue for decoupling and scaling microservices.
- **SNS** – Pub/sub messaging for sending notifications to subscribers or other services.
- **EventBridge** – Serverless event bus for routing events between AWS services and applications.
- **Step Functions** – Orchestrates multi-step workflows using visual state machines.

## Analytics

- **Athena** – Serverless interactive query service for analyzing data in S3 using SQL.
- **Redshift** – Managed data warehouse for large-scale analytics workloads.
- **Kinesis** – Real-time data streaming for ingesting and processing large data streams.

## Account & Organization Management

- **Organizations** – Centrally manage and govern multiple AWS accounts with consolidated billing.
- **Control Tower** – Sets up and governs a secure multi-account AWS environment.
- **Service Catalog** – Manages approved IT service catalogs for consistent resource provisioning.
