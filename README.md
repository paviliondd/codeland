# CodeLand — 3-Tier AWS Platform with CloudFormation

CodeLand is a learning platform (courses, lessons, in-browser code exercises)
built as a classic 3-tier architecture on AWS. The application is a React
frontend and a Flask/PostgreSQL API; the infrastructure is defined as eight
CloudFormation templates covering networking, security groups, parameter and
secret wiring, static hosting, an EC2 Image Builder AMI pipeline, a bastion
host, and an ALB + Auto Scaling compute tier.

The templates were redeployed and verified in `ap-southeast-2` (Sydney) in
December 2026: network, security groups, parameters, S3/CloudFront, the AMI
Builder IAM stack, and the bastion host reached `CREATE_COMPLETE`, and a probe
object served through CloudFront returned HTTP 200.

## Architecture

```mermaid
flowchart TB
    User([User]) --> CF[CloudFront]
    CF --> S3[(S3 static website bucket)]
    User --> ALB[Application Load Balancer]
    subgraph VPC[VPC 10.1.0.0/16 · 2 AZs]
        subgraph PUB[Public subnets 10.1.1.0/24 · 10.1.2.0/24]
            ALB
            NAT[NAT Gateway]
            BAS[Bastion host]
        end
        subgraph APP[Private app subnets 10.1.11.0/24 · 10.1.12.0/24]
            ASG[Auto Scaling Group<br/>EC2 from custom AMI]
        end
        subgraph DB[Private DB subnets 10.1.21.0/24 · 10.1.22.0/24]
            RDS[(RDS PostgreSQL<br/>provisioned separately)]
        end
    end
    ALB --> ASG
    ASG --> RDS
    ASG --> NAT
    BAS -.->|SSM Session Manager| RDS
    IB[EC2 Image Builder pipeline] -->|builds AMI| ASG
    SSM[SSM Parameter Store] -.-> ASG
    SM[Secrets Manager] -.-> ASG
    S3IMG[(S3 image bucket)] -.-> ASG
```

## Repository layout

| Path | Contents |
| --- | --- |
| `soa-project-frontend/` | React 19 + TypeScript single-page app |
| `soa-project-backend/` | Flask API, PostgreSQL models, Docker setup |
| `soa-project-infra/cfn-template/` | Eight CloudFormation templates (below) |

## Infrastructure templates

Deploy in numeric order; later stacks import exports from earlier ones.

| # | Template | Creates |
| --- | --- | --- |
| 1 | `1. d-soa-network.yaml` | VPC `10.1.0.0/16`, 6 subnets (public / private-app / private-db across 2 AZs), Internet Gateway, NAT Gateway, S3 gateway VPC endpoint |
| 2 | `2. d-soa-security-groups.yaml` | Security groups for ALB, EC2 app tier, RDS, and bastion |
| 3 | `3. d-soa-parameter.yaml` | SSM parameters consumed by the app tier |
| 4 | `4. d-soa-cf-s3.yaml` | Static website bucket, image bucket, CloudFront distribution, EC2 instance profile |
| 5.1 | `5. d-soa-ami-builder/5.1 iam-stack.yaml` | IAM roles/profile for Image Builder, its Lambda orchestrator, and Step Functions |
| 5.2 | `5. d-soa-ami-builder/5.2 pipeline-stack.yaml` | Image Builder component/recipe/infrastructure/distribution/pipeline plus Lambda + Step Functions build monitor |
| 6 | `6. d-soa-bastion.yaml` | Bastion EC2 in a public subnet, reachable through SSM Session Manager |
| 7 | `7. d-soa-compute.yaml` | Launch template, ALB, target group, Auto Scaling Group (min 1 / max 2) |

Notes from the verification deploy:

- The AMI Builder pipeline template imports exports from a stack named exactly
  `d-soa-ami-builder-iam`, so deploy template 5.1 with that stack name.
- The pipeline's default `GitRepositoryUrl`/`GitBranchName` parameters point
  at the original course backend repository. Point them at your own backend
  repository before starting a build, and check the component's app directory
  layout matches that repository.
- Bucket names in template 4 are built from a long prefix plus account ID and
  region. In long region names such as `ap-southeast-2` the static bucket
  name exceeds S3's 63-character limit; shorten the prefix (for example
  `soa-codeland-static-…`) before deploying there.
- RDS PostgreSQL and its Secrets Manager secret are prerequisites created
  outside these templates; the parameter template wires their values into SSM
  for the app tier. Store the database secret as a `SecureString`, not a plain
  `String`.
- The target group health check path must match the API prefix
  (`/api/users/ping`); the template's `/users/ping` leaves targets unhealthy.

## Deploy

```bash
REGION=ap-southeast-2
TPL=soa-project-infra/cfn-template

aws cloudformation deploy --stack-name soa-network \
  --template-file "$TPL/1. d-soa-network.yaml" --region $REGION

aws cloudformation deploy --stack-name soa-security-groups \
  --template-file "$TPL/2. d-soa-security-groups.yaml" --region $REGION \
  --parameter-overrides VpcId=<vpc-id-from-network-stack>

# ... parameters, cf-s3 (CAPABILITY_NAMED_IAM), then:
aws cloudformation deploy --stack-name d-soa-ami-builder-iam \
  --template-file "$TPL/5. d-soa-ami-builder/5.1 iam-stack.yaml" \
  --region $REGION --capabilities CAPABILITY_NAMED_IAM
```

After the Image Builder pipeline produces an AMI, deploy template 7 with that
AMI ID to bring up the ALB and Auto Scaling Group, then verify the target
group reports healthy targets before sending traffic.

## Application

- **Frontend** — React 19, TypeScript, built to static assets and served from
  S3 behind CloudFront.
- **Backend** — Flask API under `/api`, PostgreSQL via SQLAlchemy, packaged
  with Docker. The AMI bakes the backend and its systemd service so Auto
  Scaling instances boot ready to serve.
- **Config** — runtime values come from SSM Parameter Store; the database
  credential comes from Secrets Manager.

## Security notes

- App instances run only in private subnets; the ALB is the single public
  entry point for the API, and the bastion is reached through SSM Session
  Manager rather than open SSH.
- The code-exercise validation endpoint executes submitted code. Treat it as
  untrusted-code execution: keep it off the public internet or isolate it in a
  sandbox before any real deployment, and remove seed/demo accounts and
  passwords from the repository.
- GitHub Actions workflows must live in `.github/workflows/` at the repository
  root to run; the copies under `soa-project-backend/.github/` are inert
  until moved.

## Teardown

Delete stacks in reverse order (compute → bastion → pipeline → IAM → cf-s3 →
parameters → security groups → network), emptying the S3 buckets first. The
NAT Gateway bills hourly until the network stack is deleted.
