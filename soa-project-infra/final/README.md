# Final Infrastructure Template Set

This folder contains the preferred CloudFormation template set for the final CodeLand.io backend infrastructure. It provisions a 3-tier network, security groups, application parameters, ECS/Fargate compute, an Application Load Balancer, and a bastion host.

For the full infrastructure guide, see `../README.md`.

## Template Summary

| File | Purpose | Main Resources |
| --- | --- | --- |
| `cfn-template/1. d-soa-network.yaml` | Core networking | VPC, 6 subnets, Internet Gateway, NAT Gateway, route tables, S3 Gateway Endpoint |
| `cfn-template/2. d-soa-security-groups.yaml` | Network access rules | ALB security group, ECS task security group, RDS security group, bastion security group |
| `cfn-template/3. d-soa-parameter.yaml` | Application parameters | SSM parameters for secret key, DB URL, DB secret name |
| `cfn-template/4. d-soa-compute.yaml` | Backend compute | ECR, CloudWatch Logs, ECS cluster, Fargate task definition, ECS service, ALB, target group, autoscaling |
| `cfn-template/5. d-soa-bastion.yaml` | Administration host | EC2 bastion host, IAM role, SSM Session Manager support, PostgreSQL client, helper scripts |

## Recommended Deployment Order

1. Deploy `1. d-soa-network.yaml`.
2. Deploy `2. d-soa-security-groups.yaml` with the VPC ID from the network stack.
3. Deploy `3. d-soa-parameter.yaml`.
4. Create or update the RDS/PostgreSQL database and Secrets Manager secret if they are managed outside these templates.
5. Update these SSM parameters with real values:
   - `soa-param-codeland-secret-key`
   - `soa-param-codeland-db-url`
   - `soa-param-codeland-db-secret-name`
6. Deploy `4. d-soa-compute.yaml` with VPC, subnet, and security group IDs.
7. Build and push the backend Docker image to the ECR repository output by the compute stack.
8. Increase the ECS `DesiredCount` and roll out the backend service.
9. Deploy `5. d-soa-bastion.yaml`.
10. Use the bastion host for DB checks, migrations, and operational access.

## Sample Commands

Validate a template:

```bash
aws cloudformation validate-template \
  --template-body "file://cfn-template/1. d-soa-network.yaml"
```

Deploy network:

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

Deploy parameters:

```bash
aws cloudformation deploy \
  --stack-name soa-parameters \
  --template-file "cfn-template/3. d-soa-parameter.yaml"
```

Deploy compute:

```bash
aws cloudformation deploy \
  --stack-name soa-compute \
  --template-file "cfn-template/4. d-soa-compute.yaml" \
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
  --template-file "cfn-template/5. d-soa-bastion.yaml" \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    KeyPairName=<existing-key-pair-name> \
    VpcId=<vpc-id> \
    SubnetId=<public-subnet-id> \
    SecurityGroupId=<bastion-sg-id>
```

## Bastion Access

Connect through AWS Systems Manager Session Manager:

```bash
aws ssm start-session --target <bastion-instance-id> --region <region>
```

Inside the session:

```bash
sudo su -
su - ec2-user
```

Connect to the database:

```bash
./connect-db.sh
```

Read SOA parameters:

```bash
./get-soa-params.sh
```

## Important Notes

- The backend in this workspace uses the `/api` route prefix.
- The local backend health check is `/api/users/ping`.
- `cfn-template/4. d-soa-compute.yaml` currently uses `HealthCheckPath: /users/ping`. If production keeps the `/api` prefix, update it to `/api/users/ping`.
- The compute task definition currently includes development defaults such as `DB_PASSWORD=postgres`, `DB_URL=db:5432/dev`, and `SECRET_KEY=my_precious`. Replace these with real SSM/Secrets Manager-backed production values.
- `sql-hepper.sql` is a psql helper cheat sheet, not an application migration file.
