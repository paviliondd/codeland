# SOA Project Infrastructure

This folder contains the CloudFormation templates and operational notes for provisioning the AWS infrastructure used by the CodeLand.io / SOA project. The infrastructure follows a 3-tier design: a public tier for the ALB and bastion host, a private app tier for the backend service, and a private DB tier for PostgreSQL/RDS.

## Table Of Contents

- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Architecture](#architecture)
- [Final Template Set](#final-template-set)
- [Project1 Template Set](#project1-template-set)
- [Recommended Deployment Order](#recommended-deployment-order)
- [Sample AWS CLI Commands](#sample-aws-cli-commands)
- [Bastion And Database Access](#bastion-and-database-access)
- [Important Parameters](#important-parameters)
- [Pre-Deployment Checklist](#pre-deployment-checklist)
- [Operational Notes](#operational-notes)

## Overview

This repository provides Infrastructure as Code for the following components:

- 3-tier VPC with 6 subnets.
- Internet Gateway, NAT Gateway, and route tables.
- S3 Gateway Endpoint for private subnet access to S3.
- Security groups for the ALB, backend app tier, database, and bastion host.
- Systems Manager Parameter Store values for the application secret key, DB URL, and DB secret name.
- ECS/Fargate backend, ALB, ECR, CloudWatch Logs, and autoscaling in the `final` template set.
- Bastion EC2 host with AWS Systems Manager Session Manager support for database administration and migrations.
- Optional CloudFront/S3 static hosting, image bucket, AMI Builder, and EC2 Auto Scaling Group in the `project1` template set.

## Directory Structure

```text
soa-project-infra/
|-- README.md
|-- .gitignore
|-- final/
|   |-- README.md
|   |-- sql-hepper.sql
|   |-- cfn-template/
|       |-- 1. d-soa-network.yaml
|       |-- 2. d-soa-security-groups.yaml
|       |-- 3. d-soa-parameter.yaml
|       |-- 4. d-soa-compute.yaml
|       |-- 5. d-soa-bastion.yaml
|-- project1/
    |-- sql-hepper.sql
    |-- cfn-template/
        |-- 1. d-soa-network.yaml
        |-- 2. d-soa-security-groups.yaml
        |-- 3. d-soa-parameter.yaml
        |-- 4. d-soa-cf-s3-stack.yaml
        |-- 5. d-soa-ami-builder/
        |   |-- 5.1 iam-stack.yaml
        |   |-- 5.2 pipeline-stack.yaml
        |-- 6. d-soa-bastion.yaml
        |-- 7. d-soa-compute.yaml
```

## Architecture

```mermaid
flowchart LR
    User["User / Browser"] --> ALB["Application Load Balancer"]
    ALB --> App["Private App Tier: ECS Tasks or EC2 ASG"]
    App --> DB["Private DB Tier: PostgreSQL / RDS"]
    App --> S3["S3: Profile Images / Static Assets"]
    App --> SSM["SSM Parameter Store"]
    App --> Secrets["Secrets Manager"]
    Admin["Admin"] --> SSMSession["SSM Session Manager"]
    SSMSession --> Bastion["Bastion Host"]
    Bastion --> DB
```

Network layout:

- Public subnets: ALB, NAT Gateway, and bastion host.
- Private app subnets: ECS/Fargate tasks or EC2 app instances.
- Private DB subnets: PostgreSQL/RDS.
- S3 Gateway Endpoint: allows private route tables to reach S3 without public internet routing.

## Final Template Set

`final/cfn-template` is the preferred template set for the final deployment path.

| File | Purpose | Main Resources |
| --- | --- | --- |
| `1. d-soa-network.yaml` | Creates the core network | VPC, 6 subnets, IGW, NAT Gateway, route tables, S3 Gateway Endpoint |
| `2. d-soa-security-groups.yaml` | Creates network security rules | ALB SG, ECS task SG, RDS SG, Bastion SG |
| `3. d-soa-parameter.yaml` | Creates application config parameters | `soa-param-codeland-secret-key`, `soa-param-codeland-db-url`, `soa-param-codeland-db-secret-name` |
| `4. d-soa-compute.yaml` | Creates backend compute resources | ECS cluster, ECS service, Fargate task definition, ALB, target group, ECR, CloudWatch Logs, autoscaling |
| `5. d-soa-bastion.yaml` | Creates the bastion host | AL2023 EC2 instance, IAM role, SSM agent, PostgreSQL client, helper scripts |

Important outputs:

- Network stack: VPC ID, subnet IDs, route table IDs, NAT Gateway ID, S3 endpoint ID.
- Security stack: ALB/ECS/RDS/Bastion security group IDs.
- Compute stack: ECR repository URI, ALB DNS name, ECS cluster name, ECS service name, task role ARNs.
- Bastion stack: EC2 instance ID, public/private IP, SSM command, DB connection script path.

## Project1 Template Set

`project1/cfn-template` is a more complete experimental or extended deployment path. It is useful when the deployment needs CloudFront/S3 hosting, an image bucket, AMI Builder, or an EC2 Auto Scaling Group.

| File | Purpose |
| --- | --- |
| `1. d-soa-network.yaml` | 3-tier network, similar to the `final` network template |
| `2. d-soa-security-groups.yaml` | Security groups for ALB, EC2 app tier, RDS, and bastion |
| `3. d-soa-parameter.yaml` | SSM parameters |
| `4. d-soa-cf-s3-stack.yaml` | S3 static website bucket, image storage bucket, CloudFront distribution, IAM role/instance profile, SSM bucket parameter |
| `5. d-soa-ami-builder/5.1 iam-stack.yaml` | IAM roles for EC2 Image Builder, Lambda, and Step Functions |
| `5. d-soa-ami-builder/5.2 pipeline-stack.yaml` | Image Builder pipeline, build component, state machine, Lambda monitor, AMI ID output |
| `6. d-soa-bastion.yaml` | Bastion host |
| `7. d-soa-compute.yaml` | EC2 Launch Template, Auto Scaling Group, ALB, Target Group |

Main difference:

- `final` runs the backend on ECS/Fargate.
- `project1` includes an EC2 Auto Scaling Group deployment path and an AMI Builder pipeline.

## Recommended Deployment Order

Recommended order for the `final` template set:

1. Deploy the network stack.
2. Deploy the security groups stack, using the VPC ID from the network output.
3. Deploy the parameter stack.
4. Create or update RDS/DB and Secrets Manager if the database is managed outside these templates.
5. Update SSM parameters:
   - `soa-param-codeland-db-url`
   - `soa-param-codeland-db-secret-name`
   - `soa-param-codeland-secret-key`
6. Deploy the compute stack with VPC, subnet, and security group IDs.
7. Build and push the backend Docker image to the ECR repository output by the compute stack.
8. Update the ECS desired count and roll out the new task definition/image.
9. Deploy the bastion stack with a public subnet and bastion security group.
10. Run migrations or seed data from the bastion host if needed.

Recommended order for the `project1` template set:

1. Network.
2. Security groups.
3. Parameters.
4. CloudFront/S3 stack if static frontend hosting and image storage are needed.
5. AMI Builder IAM stack.
6. AMI Builder pipeline stack.
7. EC2/ASG compute stack using the AMI ID output from the pipeline.
8. Bastion.

## Sample AWS CLI Commands

Set a default region:

```bash
aws configure set region us-east-1
```

Validate a template:

```bash
aws cloudformation validate-template \
  --template-body "file://final/cfn-template/1. d-soa-network.yaml"
```

Deploy the network stack:

```bash
aws cloudformation deploy \
  --stack-name soa-network \
  --template-file "final/cfn-template/1. d-soa-network.yaml"
```

Deploy security groups:

```bash
aws cloudformation deploy \
  --stack-name soa-security-groups \
  --template-file "final/cfn-template/2. d-soa-security-groups.yaml" \
  --parameter-overrides VpcId=<vpc-id>
```

Deploy SSM parameters:

```bash
aws cloudformation deploy \
  --stack-name soa-parameters \
  --template-file "final/cfn-template/3. d-soa-parameter.yaml"
```

Deploy ECS/Fargate compute:

```bash
aws cloudformation deploy \
  --stack-name soa-compute \
  --template-file "final/cfn-template/4. d-soa-compute.yaml" \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    VPCId=<vpc-id> \
    PublicSubnet1Id=<public-subnet-1-id> \
    PublicSubnet2Id=<public-subnet-2-id> \
    PrivateAppSubnet1Id=<private-app-subnet-1-id> \
    PrivateAppSubnet2Id=<private-app-subnet-2-id> \
    ALBSecurityGroupId=<alb-sg-id> \
    AppSecurityGroupId=<ecs-task-sg-id> \
    ServiceName=codeland-api \
    DesiredCount=1
```

Deploy bastion:

```bash
aws cloudformation deploy \
  --stack-name soa-bastion \
  --template-file "final/cfn-template/5. d-soa-bastion.yaml" \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    KeyPairName=<existing-key-pair-name> \
    VpcId=<vpc-id> \
    SubnetId=<public-subnet-id> \
    SecurityGroupId=<bastion-sg-id> \
    InstanceType=t3.micro
```

Read stack outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name soa-compute \
  --query "Stacks[0].Outputs"
```

## Bastion And Database Access

After deploying the bastion stack, use the `SSMSessionCommand` output or run:

```bash
aws ssm start-session --target <bastion-instance-id> --region <region>
```

Inside the session:

```bash
sudo su -
su - ec2-user
```

Connect to the database using the helper script created by the bastion user data:

```bash
./connect-db.sh
```

Read SOA parameters:

```bash
./get-soa-params.sh
```

Run backend migrations from the bastion host:

```bash
cd /home/ec2-user/projects
git clone <backend-repository-url>
cd soa-project-backend
```

Then create the required `.env` file or use the backend scripts to fetch the DB URL and secret values, and run migrations according to the backend README.

## Important Parameters

SSM parameters:

- `soa-param-codeland-secret-key`: Flask/JWT secret key.
- `soa-param-codeland-db-url`: database endpoint, usually `<rds-endpoint>:5432/dev` or the equivalent DB host string.
- `soa-param-codeland-db-secret-name`: Secrets Manager secret name containing DB username/password.
- `soa-param-codeland-static-bucket-name`: static/profile image bucket name when using the S3/CloudFront stack in `project1`.

Compute parameters:

- `ServiceName`: service name, default `codeland-api`.
- `ContainerPort`: container port, default `80`.
- `DesiredCount`: initial ECS task count. The `final` template defaults to `0`, so set it to `1` or higher when the service should run.
- `MinCapacity` and `MaxCapacity`: ECS autoscaling limits.
- `TargetCPUUtilization` and `TargetMemoryUtilization`: autoscaling target thresholds.

## Pre-Deployment Checklist

- AWS CLI is configured for the correct account and region.
- The deploying IAM user/role can manage CloudFormation, EC2, ECS, ECR, IAM, ELBv2, Logs, SSM, Secrets Manager, and S3.
- An EC2 Key Pair exists if deploying the bastion template with `KeyPairName`.
- The target region has enough Availability Zones for the subnet layout.
- CIDR blocks do not overlap with existing VPC or on-prem networks.
- DB/RDS and Secrets Manager are ready if compute will connect to a production database.
- SSM DB URL and secret name values are correct.
- The backend image tagged `latest` has been pushed to ECR before increasing `DesiredCount`.
- Frontend `VITE_API_URL` points to the correct ALB DNS name or custom domain.

Important note for the current backend:

- The Flask backend in this workspace registers routes with the `/api` prefix.
- The local health check is `http://localhost:5001/api/users/ping`.
- `final/cfn-template/4. d-soa-compute.yaml` currently defines the target group health check as `HealthCheckPath: /users/ping`. If production keeps the `/api` prefix, change it to `/api/users/ping` before deployment.
- The compute task definition currently contains development-like hard-coded values such as `DB_PASSWORD=postgres`, `DB_URL=db:5432/dev`, and `SECRET_KEY=my_precious`. For production, replace these with SSM/Secrets Manager-backed values or correct RDS environment values.

## Operational Notes

- Use CloudFormation stack outputs to pass values between stacks and reduce copy/paste mistakes.
- Use HTTPS on the ALB for production by adding an ACM certificate and a port 443 listener.
- Tighten IAM policies before production. Some roles currently use broad managed policies such as `AmazonS3FullAccess`, `AmazonSSMFullAccess`, and `SecretsManagerReadWrite`.
- Prefer SSM Session Manager for bastion access and avoid opening public SSH when possible.
- For ECS/Fargate, the deployment pipeline should build the backend image, push it to ECR, and force a new ECS service deployment.
- For the EC2/ASG path in `project1`, the AMI Builder pipeline should create a new AMI before updating the compute stack.
- `sql-hepper.sql` is a psql cheat sheet, not the main application migration mechanism.
