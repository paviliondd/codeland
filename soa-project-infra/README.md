# SOA Project Infrastructure

This folder contains the CloudFormation templates and operational notes for provisioning the AWS infrastructure used by the CodeLand.io / SOA project. The infrastructure uses one unified template set under `cfn-template`.

The deployment follows a 3-tier AWS design: a public tier for the ALB and bastion host, a private app tier for EC2 application instances, and a private DB tier for PostgreSQL/RDS.

## Table Of Contents

- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Architecture](#architecture)
- [Template Set](#template-set)
- [Recommended Deployment Order](#recommended-deployment-order)
- [Sample AWS CLI Commands](#sample-aws-cli-commands)
- [Bastion And Database Access](#bastion-and-database-access)
- [Important Parameters](#important-parameters)
- [Pre-Deployment Checklist](#pre-deployment-checklist)
- [Operational Notes](#operational-notes)

## Overview

This repository provides Infrastructure as Code for the following components:

- 3-tier VPC with 6 subnets.
- Internet Gateway, NAT Gateway, route tables, and an S3 Gateway Endpoint.
- Security groups for the ALB, EC2 app tier, RDS database, and bastion host.
- Systems Manager Parameter Store values for the application secret key, DB URL, and DB secret name.
- CloudFront and S3 resources for static hosting and image storage.
- IAM roles and an EC2 Image Builder pipeline for building the backend AMI.
- EC2 Launch Template, Auto Scaling Group, Application Load Balancer, and target group.
- Bastion EC2 host with AWS Systems Manager Session Manager support for database administration and migrations.

## Directory Structure

```text
soa-project-infra/
|-- README.md
|-- .gitignore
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
    ALB --> App["Private App Tier: EC2 Auto Scaling Group"]
    App --> DB["Private DB Tier: PostgreSQL / RDS"]
    App --> S3["S3: Static Assets / Profile Images"]
    App --> SSM["SSM Parameter Store"]
    App --> Secrets["Secrets Manager"]
    Admin["Admin"] --> SSMSession["SSM Session Manager"]
    SSMSession --> Bastion["Bastion Host"]
    Bastion --> DB
```

Network layout:

- Public subnets: ALB, NAT Gateway, and bastion host.
- Private app subnets: EC2 application instances in an Auto Scaling Group.
- Private DB subnets: PostgreSQL/RDS.
- S3 Gateway Endpoint: allows private route tables to reach S3 without public internet routing.

## Template Set

| File | Purpose | Main Resources |
| --- | --- | --- |
| `1. d-soa-network.yaml` | Creates the core network | VPC, 6 subnets, Internet Gateway, NAT Gateway, route tables, S3 Gateway Endpoint |
| `2. d-soa-security-groups.yaml` | Creates network security rules | ALB SG, EC2 app SG, RDS SG, Bastion SG |
| `3. d-soa-parameter.yaml` | Creates application config parameters | `soa-param-codeland-secret-key`, `soa-param-codeland-db-url`, `soa-param-codeland-db-secret-name` |
| `4. d-soa-cf-s3-stack.yaml` | Creates static asset and image storage infrastructure | S3 static bucket, S3 image bucket, CloudFront distribution, IAM role, instance profile, SSM bucket parameter |
| `5. d-soa-ami-builder/5.1 iam-stack.yaml` | Creates IAM resources for AMI builds | Image Builder role/profile, Lambda role, Step Functions role |
| `5. d-soa-ami-builder/5.2 pipeline-stack.yaml` | Creates the backend AMI build flow | Image Builder component, recipe, infrastructure config, distribution config, pipeline, Lambda monitor, Step Functions state machine |
| `6. d-soa-bastion.yaml` | Creates the bastion host | AL2023 EC2 instance, IAM role, SSM agent, PostgreSQL client, helper scripts |
| `7. d-soa-compute.yaml` | Creates the backend compute layer | EC2 Launch Template, Auto Scaling Group, ALB, listener, target group |

Important outputs:

- Network stack: VPC ID, subnet IDs, route table IDs, NAT Gateway ID, S3 endpoint ID.
- Security groups stack: ALB, EC2 app, RDS, and bastion security group IDs.
- CloudFront/S3 stack: CloudFront distribution ID/domain, static bucket, image bucket, EC2 instance profile ARN.
- AMI Builder pipeline stack: image pipeline ARN and the successfully built AMI ID.
- Compute stack: ALB DNS name, Auto Scaling Group name, Launch Template ID, target group ARN.
- Bastion stack: EC2 instance ID, public/private IP, SSM command, DB connection helper paths.

## Recommended Deployment Order

1. Deploy the network stack.
2. Deploy the security groups stack, using the VPC ID from the network output.
3. Deploy the SSM parameter stack.
4. Create or update RDS/DB and Secrets Manager if the database is managed outside these templates.
5. Update SSM parameters:
   - `soa-param-codeland-db-url`
   - `soa-param-codeland-db-secret-name`
   - `soa-param-codeland-secret-key`
6. Deploy the CloudFront/S3 stack if static frontend hosting or image storage is needed.
7. Deploy the AMI Builder IAM stack.
8. Deploy the AMI Builder pipeline stack and wait for a successful AMI output.
9. Deploy the EC2/ASG compute stack using the AMI ID from the pipeline output.
10. Deploy the bastion stack with a public subnet and bastion security group.
11. Run migrations or seed data from the bastion host if needed.

## Sample AWS CLI Commands

Set a default region:

```bash
aws configure set region us-east-1
```

Validate a template:

```bash
aws cloudformation validate-template \
  --template-body "file://cfn-template/1. d-soa-network.yaml"
```

Deploy the network stack:

```bash
aws cloudformation deploy \
  --stack-name soa-network \
  --template-file "cfn-template/1. d-soa-network.yaml"
```

Deploy security groups:

```bash
aws cloudformation deploy \
  --stack-name soa-security-groups \
  --template-file "cfn-template/2. d-soa-security-groups.yaml" \
  --parameter-overrides VpcId=<vpc-id>
```

Deploy SSM parameters:

```bash
aws cloudformation deploy \
  --stack-name soa-parameters \
  --template-file "cfn-template/3. d-soa-parameter.yaml"
```

Deploy CloudFront/S3 resources:

```bash
aws cloudformation deploy \
  --stack-name soa-cf-s3 \
  --template-file "cfn-template/4. d-soa-cf-s3-stack.yaml" \
  --capabilities CAPABILITY_NAMED_IAM
```

Deploy AMI Builder IAM resources:

```bash
aws cloudformation deploy \
  --stack-name d-soa-ami-builder-iam \
  --template-file "cfn-template/5. d-soa-ami-builder/5.1 iam-stack.yaml" \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    DBUrlParameterPath=soa-param-codeland-db-url \
    DBPasswordSecretId=<db-secret-id>
```

Deploy the AMI Builder pipeline:

```bash
aws cloudformation deploy \
  --stack-name soa-ami-builder-pipeline \
  --template-file "cfn-template/5. d-soa-ami-builder/5.2 pipeline-stack.yaml" \
  --parameter-overrides \
    VpcId=<vpc-id> \
    SubnetId=<private-app-subnet-id> \
    SecurityGroupId=<app-sg-id> \
    GitRepositoryUrl=<backend-repository-url> \
    GitBranchName=<branch-name>
```

Deploy EC2/ASG compute:

```bash
aws cloudformation deploy \
  --stack-name soa-compute \
  --template-file "cfn-template/7. d-soa-compute.yaml" \
  --parameter-overrides \
    VPCId=<vpc-id> \
    PublicSubnet1Id=<public-subnet-1-id> \
    PublicSubnet2Id=<public-subnet-2-id> \
    PrivateAppSubnet1Id=<private-app-subnet-1-id> \
    PrivateAppSubnet2Id=<private-app-subnet-2-id> \
    ALBSecurityGroupId=<alb-sg-id> \
    AppSecurityGroupId=<app-sg-id> \
    ServiceName=codeland-api \
    AMIId=<ami-id> \
    InstanceType=t3.micro
```

Deploy bastion:

```bash
aws cloudformation deploy \
  --stack-name soa-bastion \
  --template-file "cfn-template/6. d-soa-bastion.yaml" \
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

Then create the required `.env` file or use backend scripts to fetch the DB URL and secret values, and run migrations according to the backend README.

## Important Parameters

SSM parameters:

- `soa-param-codeland-secret-key`: Flask/JWT secret key.
- `soa-param-codeland-db-url`: database endpoint, usually `<rds-endpoint>:5432/dev` or the equivalent DB host string.
- `soa-param-codeland-db-secret-name`: Secrets Manager secret name containing DB username/password.
- `soa-param-codeland-static-bucket-name`: bucket name written by the CloudFront/S3 stack for application asset access.

AMI Builder parameters:

- `DBUrlParameterPath`: SSM parameter name or path that stores the DB URL.
- `DBPasswordSecretId`: Secrets Manager secret ID used by the image build.
- `VpcId`, `SubnetId`, `SecurityGroupId`: network placement for the builder instance.
- `GitRepositoryUrl`: backend repository URL cloned during the image build.
- `GitBranchName`: backend branch checked out during the image build.

Compute parameters:

- `VPCId`: VPC where the ALB and Auto Scaling Group are deployed.
- `PublicSubnet1Id` and `PublicSubnet2Id`: public subnets for the ALB.
- `PrivateAppSubnet1Id` and `PrivateAppSubnet2Id`: private app subnets for EC2 instances.
- `ALBSecurityGroupId`: security group attached to the ALB.
- `AppSecurityGroupId`: security group attached to EC2 app instances.
- `ServiceName`: service name used in resource names, default `codeland-api`.
- `AMIId`: AMI ID produced by the AMI Builder pipeline.
- `InstanceType`: EC2 instance type for the Launch Template.

## Pre-Deployment Checklist

- AWS CLI is configured for the correct account and region.
- The deploying IAM user/role can manage CloudFormation, EC2, ELBv2, Auto Scaling, IAM, S3, CloudFront, SSM, Secrets Manager, Lambda, Step Functions, and EC2 Image Builder.
- An EC2 Key Pair exists if deploying the bastion template with `KeyPairName`.
- The target region has enough Availability Zones for the subnet layout.
- CIDR blocks do not overlap with existing VPC or on-prem networks.
- DB/RDS and Secrets Manager are ready if compute will connect to a production database.
- SSM DB URL and secret name values are correct.
- The AMI Builder pipeline has produced a valid backend AMI before deploying the compute stack.
- Frontend `VITE_API_URL` points to the correct ALB DNS name or custom domain.

Important note for the current backend:

- The Flask backend in this workspace registers routes with the `/api` prefix.
- The local health check is `http://localhost:5001/api/users/ping`.
- `cfn-template/7. d-soa-compute.yaml` currently defines the target group health check as `HealthCheckPath: /users/ping`. If production keeps the `/api` prefix, change it to `/api/users/ping` before deployment.

## Operational Notes

- Use CloudFormation stack outputs to pass values between stacks and reduce copy/paste mistakes.
- Use HTTPS on the ALB for production by adding an ACM certificate and a port 443 listener.
- Tighten IAM policies before production. Some roles currently use broad managed policies such as `AmazonS3FullAccess`, `AmazonSSMFullAccess`, and `SecretsManagerReadWrite`.
- Prefer SSM Session Manager for bastion access and avoid opening public SSH when possible.
- Rebuild the backend AMI through the AMI Builder pipeline before rolling out application changes to the EC2 Auto Scaling Group.
