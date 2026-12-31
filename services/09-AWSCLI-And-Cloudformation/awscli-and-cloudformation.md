# AWS CLI + CloudFormation - Complete Guide

## Table of Contents
1. [AWS Management Methods](#aws-management-methods)
2. [AWS CLI Overview](#aws-cli-overview)
3. [15 Essential AWS CLI Commands](#15-essential-aws-cli-commands)
4. [AWS CloudFormation Overview](#aws-cloudformation-overview)
5. [CloudFormation Components](#cloudformation-components)
6. [Creating Your First Stack](#creating-your-first-stack)
7. [CloudFormation Best Practices](#cloudformation-best-practices)
8. [CLI vs CloudFormation vs Terraform](#cli-vs-cloudformation-vs-terraform)
9. [Troubleshooting](#troubleshooting)

---

## AWS Management Methods

AWS provides multiple ways to interact with and manage cloud resources.

```mermaid
graph TB
    AWS["AWS Cloud"]
    
    AWS --> Console["AWS Management Console<br/>Visual GUI Interface"]
    AWS --> CLI["AWS CLI<br/>Command Line Interface"]
    AWS --> CF["AWS CloudFormation<br/>Infrastructure as Code"]
    AWS --> TF["Terraform<br/>Multi-Cloud IaC"]
    
    Console --> C1["Click buttons<br/>Visual creation"]
    CLI --> C2["Type commands<br/>Terminal automation"]
    CF --> C3["YAML/JSON templates<br/>AWS-native IaC"]
    TF --> C4["HCL files<br/>Multi-cloud support"]
    
    style AWS fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Console fill:#FFD700,stroke:#232F3E,color:#000
    style CLI fill:#FFD700,stroke:#232F3E,color:#000
    style CF fill:#FFD700,stroke:#232F3E,color:#000
    style TF fill:#A9A9A9,stroke:#232F3E,color:#000
    style C1 fill:#1B3B6F,stroke:#fff,color:#fff
    style C2 fill:#1B3B6F,stroke:#fff,color:#fff
    style C3 fill:#1B3B6F,stroke:#fff,color:#fff
    style C4 fill:#666,stroke:#fff,color:#fff
```

### Comparison Table

| Method | How It Works | When to Use |
|--------|--------------|-------------|
| **AWS Console** | Graphical interface - click to create | Learning, one-time tasks, visual exploration |
| **AWS CLI** | Terminal commands | Automation, scripting, quick operations |
| **CloudFormation** | YAML/JSON templates for AWS | Repeatable AWS infrastructure, version control |
| **Terraform** | HCL files for multi-cloud | Multi-cloud deployments, team preference |

### The Easy Way to Remember

```mermaid
graph LR
    A["Console<br/>I CLICK to create"] --> B["CLI<br/>I TYPE commands"]
    B --> C["CloudFormation<br/>I WRITE infrastructure<br/>for AWS"]
    C --> D["Terraform<br/>I WRITE infrastructure<br/>for multiple clouds"]
    
    style A fill:#FFD700,stroke:#232F3E,color:#000
    style B fill:#FFD700,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#A9A9A9,stroke:#232F3E,color:#000
```

---

## AWS CLI Overview

**AWS CLI (Command Line Interface)** allows you to interact with AWS services using commands in your terminal instead of clicking buttons in the console.

### Why Use AWS CLI?

```mermaid
graph TB
    Why["Why AWS CLI?"]
    
    Why --> Auto["Automation<br/>Script repetitive tasks"]
    Why --> Speed["Speed<br/>Faster than clicking"]
    Why --> Script["Scripting<br/>Integrate with bash/python"]
    Why --> CICD["CI/CD<br/>Deploy from pipelines"]
    Why --> Batch["Batch Operations<br/>Manage 100 instances at once"]
    
    style Why fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Auto fill:#FFD700,stroke:#232F3E,color:#000
    style Speed fill:#FFD700,stroke:#232F3E,color:#000
    style Script fill:#FFD700,stroke:#232F3E,color:#000
    style CICD fill:#FFD700,stroke:#232F3E,color:#000
    style Batch fill:#FFD700,stroke:#232F3E,color:#000
```

### Basic Syntax

```bash
aws <service> <operation> [options]
```

**Example:**
```bash
aws ec2 describe-instances
```

**Breaking it down:**
- `aws` - The CLI tool
- `ec2` - AWS service (EC2)
- `describe-instances` - Operation to perform
- `[options]` - Additional flags (optional)

### Installation

**Linux/macOS:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

**Windows:**
Download and install from: https://aws.amazon.com/cli/

**Verify installation:**
```bash
aws --version
# Output: aws-cli/2.x.x Python/3.x.x
```

---

## 15 Essential AWS CLI Commands

### Category A: Configuration & Authentication

#### 1. Configure AWS CLI

```bash
aws configure
```

**What it does:**
Sets up your AWS credentials and default settings.

**Interactive prompts:**
```
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: ap-south-1
Default output format [None]: json
```

**Configuration files created:**
```
~/.aws/credentials
~/.aws/config
```

**Use profiles for multiple accounts:**
```bash
aws configure --profile production
aws configure --profile development
```

**Use a profile:**
```bash
aws s3 ls --profile production
```

---

#### 2. Check Your AWS Identity

```bash
aws sts get-caller-identity
```

**Output:**
```json
{
    "UserId": "AIDAI23HXS4EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/DevUser"
}
```

**What it tells you:**
- **UserId**: Your IAM user ID
- **Account**: AWS account number
- **Arn**: Full ARN of your identity

**Why it's useful:**
- Verify which AWS account you're using
- Confirm credentials are working
- Essential when managing multiple accounts

---

### Category B: EC2 Commands

#### 3. List EC2 Instances

```bash
aws ec2 describe-instances
```

**More useful - filtered output:**
```bash
# Show only instance IDs and states
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name]' \
  --output table
```

**Output:**
```
--------------------------------
|     DescribeInstances        |
+------------------+-----------+
|  i-1234567890ab  |  running  |
|  i-0987654321ab  |  stopped  |
+------------------+-----------+
```

---

#### 4. Start an EC2 Instance

```bash
aws ec2 start-instances --instance-ids i-1234567890abcdef0
```

**Output:**
```json
{
    "StartingInstances": [
        {
            "InstanceId": "i-1234567890abcdef0",
            "CurrentState": {
                "Code": 0,
                "Name": "pending"
            },
            "PreviousState": {
                "Code": 80,
                "Name": "stopped"
            }
        }
    ]
}
```

**Start multiple instances:**
```bash
aws ec2 start-instances \
  --instance-ids i-1234567890abcdef0 i-0987654321abcdef0
```

---

#### 5. Stop an EC2 Instance

```bash
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
```

**Force stop (not recommended for production):**
```bash
aws ec2 stop-instances \
  --instance-ids i-1234567890abcdef0 \
  --force
```

---

#### 6. List Available AWS Regions

```bash
aws ec2 describe-regions
```

**Get just region names:**
```bash
aws ec2 describe-regions \
  --query 'Regions[*].RegionName' \
  --output text
```

**Output:**
```
ap-south-1
us-east-1
us-west-2
eu-west-1
...
```

---

### Category C: S3 Commands

#### 7. List S3 Buckets

```bash
aws s3 ls
```

**Output:**
```
2024-01-15 10:30:00 my-first-bucket
2024-01-20 14:45:00 my-website-bucket
2024-02-01 09:15:00 backup-bucket-2024
```

**List contents of a bucket:**
```bash
aws s3 ls s3://my-first-bucket/
```

**List recursively (all files):**
```bash
aws s3 ls s3://my-first-bucket/ --recursive
```

---

#### 8. Create an S3 Bucket

```bash
aws s3 mb s3://my-unique-bucket-name-12345
```

**Output:**
```
make_bucket: my-unique-bucket-name-12345
```

**Create bucket in specific region:**
```bash
aws s3 mb s3://my-unique-bucket-name-12345 \
  --region us-west-2
```

**Important:** S3 bucket names must be:
- Globally unique across ALL AWS accounts
- 3-63 characters long
- Lowercase letters, numbers, hyphens only
- Not formatted as IP addresses

---

#### 9. Upload a File to S3

```bash
aws s3 cp index.html s3://my-unique-bucket-name/
```

**Upload with public-read ACL:**
```bash
aws s3 cp index.html s3://my-unique-bucket-name/ \
  --acl public-read
```

**Upload entire directory:**
```bash
aws s3 cp ./website/ s3://my-unique-bucket-name/ --recursive
```

**Sync directory (only upload changed files):**
```bash
aws s3 sync ./website/ s3://my-unique-bucket-name/
```

---

#### 10. Download a File from S3

```bash
aws s3 cp s3://my-unique-bucket-name/index.html .
```

**Download to specific location:**
```bash
aws s3 cp s3://my-unique-bucket-name/index.html /home/user/downloads/
```

**Download entire bucket:**
```bash
aws s3 cp s3://my-unique-bucket-name/ ./local-backup/ --recursive
```

---

### Category D: CloudFormation Commands

#### 11. Validate a CloudFormation Template

```bash
aws cloudformation validate-template \
  --template-body file://template.yaml
```

**What it checks:**
- Template syntax (YAML/JSON)
- Valid resource types
- Required properties
- Template structure

**Output (if valid):**
```json
{
    "Parameters": [],
    "Description": "My First CloudFormation Stack",
    "Capabilities": [],
    "CapabilitiesReason": "No IAM resources"
}
```

---

#### 12. Create a CloudFormation Stack

```bash
aws cloudformation create-stack \
  --stack-name my-first-stack \
  --template-body file://template.yaml
```

**With parameters:**
```bash
aws cloudformation create-stack \
  --stack-name my-web-stack \
  --template-body file://template.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-bucket-123
```

**Output:**
```json
{
    "StackId": "arn:aws:cloudformation:ap-south-1:123456789012:stack/my-first-stack/abc12345-6789"
}
```

---

#### 13. Check Stack Information

```bash
aws cloudformation describe-stacks \
  --stack-name my-first-stack
```

**Get specific stack output:**
```bash
aws cloudformation describe-stacks \
  --stack-name my-first-stack \
  --query 'Stacks[0].StackStatus' \
  --output text
```

**Possible statuses:**
- `CREATE_IN_PROGRESS` - Stack is being created
- `CREATE_COMPLETE` - Successfully created
- `CREATE_FAILED` - Creation failed
- `UPDATE_IN_PROGRESS` - Stack is being updated
- `DELETE_IN_PROGRESS` - Stack is being deleted

---

#### 14. Check Stack Events

```bash
aws cloudformation describe-stack-events \
  --stack-name my-first-stack
```

**Most recent events first:**
```bash
aws cloudformation describe-stack-events \
  --stack-name my-first-stack \
  --max-items 10
```

**Why it's useful:**
- Debug stack creation failures
- Track resource creation order
- See error messages

**Example output:**
```
Timestamp: 2024-01-15 10:30:00
ResourceStatus: CREATE_COMPLETE
ResourceType: AWS::S3::Bucket
LogicalResourceId: MyS3Bucket
```

---

#### 15. Delete a Stack

```bash
aws cloudformation delete-stack \
  --stack-name my-first-stack
```

**Wait until deletion completes:**
```bash
aws cloudformation wait stack-delete-complete \
  --stack-name my-first-stack
```

**Warning:** This will delete all resources managed by the stack (unless they have DeletionPolicy: Retain).

---

### CLI Commands Summary Table

| Category | Command | Purpose |
|----------|---------|---------|
| **Config** | `aws configure` | Set up credentials |
| **Config** | `aws sts get-caller-identity` | Check current identity |
| **EC2** | `aws ec2 describe-instances` | List instances |
| **EC2** | `aws ec2 start-instances` | Start instance |
| **EC2** | `aws ec2 stop-instances` | Stop instance |
| **EC2** | `aws ec2 describe-regions` | List regions |
| **S3** | `aws s3 ls` | List buckets |
| **S3** | `aws s3 mb` | Create bucket |
| **S3** | `aws s3 cp` | Upload/download files |
| **S3** | `aws s3 sync` | Sync directories |
| **CloudFormation** | `validate-template` | Check template syntax |
| **CloudFormation** | `create-stack` | Create stack |
| **CloudFormation** | `describe-stacks` | Get stack info |
| **CloudFormation** | `describe-stack-events` | View events |
| **CloudFormation** | `delete-stack` | Delete stack |

---

## AWS CloudFormation Overview

**AWS CloudFormation** is an Infrastructure as Code (IaC) service that lets you model and provision AWS resources using templates.

### The Core Concept

```mermaid
graph LR
    Manual["Manual Process<br/>Click click click"] --> IaC["Infrastructure as Code<br/>Define once, deploy many times"]
    
    style Manual fill:#ff4444,stroke:#232F3E,color:#fff
    style IaC fill:#44ff44,stroke:#232F3E,color:#000
```

**Instead of:**
1. Open AWS Console
2. Click EC2
3. Configure instance
4. Create security group
5. Attach IAM role
6. Repeat for each environment

**You write:**
```yaml
# template.yaml - Define everything once
Resources:
  MyEC2:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
  MyIAMRole:
    Type: AWS::IAM::Role
```

### Benefits of CloudFormation

```mermaid
graph TB
    CF["CloudFormation Benefits"]
    
    CF --> Repeat["Repeatability<br/>Deploy same infrastructure<br/>to dev, staging, prod"]
    CF --> Version["Version Control<br/>Track changes in Git"]
    CF --> Auto["Automation<br/>No manual clicks"]
    CF --> Doc["Documentation<br/>Infrastructure is self-documented"]
    CF --> Rollback["Easy Rollback<br/>Automatic on failure"]
    
    style CF fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Repeat fill:#FFD700,stroke:#232F3E,color:#000
    style Version fill:#FFD700,stroke:#232F3E,color:#000
    style Auto fill:#FFD700,stroke:#232F3E,color:#000
    style Doc fill:#FFD700,stroke:#232F3E,color:#000
    style Rollback fill:#FFD700,stroke:#232F3E,color:#000
```

---

## CloudFormation Components

### 1. Template

A **template** is a YAML or JSON file that describes your infrastructure.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: My infrastructure template

Parameters:
  # Input values

Resources:
  # AWS resources to create

Outputs:
  # Return values
```

### 2. Stack

A **stack** is a collection of AWS resources managed as a single unit.

```mermaid
graph TB
    Template["CloudFormation Template<br/>template.yaml"]
    
    Template -->|"Create Stack"| Stack["Stack: my-web-stack"]
    
    Stack --> R1["S3 Bucket<br/>Created"]
    Stack --> R2["EC2 Instance<br/>Created"]
    Stack --> R3["Security Group<br/>Created"]
    Stack --> R4["IAM Role<br/>Created"]
    
    Stack -->|"Delete Stack"| Delete["All Resources<br/>Deleted Together"]
    
    style Template fill:#FFD700,stroke:#232F3E,color:#000
    style Stack fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style R1 fill:#1B3B6F,stroke:#fff,color:#fff
    style R2 fill:#1B3B6F,stroke:#fff,color:#fff
    style R3 fill:#1B3B6F,stroke:#fff,color:#fff
    style R4 fill:#1B3B6F,stroke:#fff,color:#fff
    style Delete fill:#ff4444,stroke:#fff,color:#fff
```

### 3. Resources

The `Resources` section is the only required part of a template.

```yaml
Resources:
  LogicalResourceName:
    Type: AWS::Service::ResourceType
    Properties:
      Property1: Value1
      Property2: Value2
```

**Example:**
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-cloudformation-bucket-123
```

### 4. Parameters

**Parameters** allow you to customize your stack without modifying the template.

```yaml
Parameters:
  BucketName:
    Type: String
    Description: Name for the S3 bucket
    Default: my-default-bucket

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName
```

**Usage:**
```bash
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-custom-bucket
```

### 5. Outputs

**Outputs** return values from your stack that you might need.

```yaml
Outputs:
  BucketURL:
    Description: URL of the S3 bucket
    Value: !GetAtt MyBucket.WebsiteURL
    Export:
      Name: MyBucketURL
```

**View outputs:**
```bash
aws cloudformation describe-stacks \
  --stack-name my-stack \
  --query 'Stacks[0].Outputs'
```

---

## Creating Your First Stack

### Complete CloudFormation Workflow

```mermaid
graph TB
    Start["Start"]
    
    Start --> Write["1. Write Template<br/>template.yaml"]
    Write --> Validate["2. Validate Template<br/>aws cloudformation validate-template"]
    Validate --> Create["3. Create Stack<br/>aws cloudformation create-stack"]
    Create --> Monitor["4. Monitor Events<br/>aws cloudformation describe-stack-events"]
    Monitor --> Check{"Stack<br/>Complete?"}
    Check -->|No| Monitor
    Check -->|Yes - Success| Complete["5. Stack: CREATE_COMPLETE<br/>Resources are ready"]
    Check -->|Yes - Failed| Failed["5. Stack: CREATE_FAILED<br/>Check events for errors"]
    Complete --> Use["6. Use Resources"]
    Use --> Update["7. Update Stack (optional)<br/>aws cloudformation update-stack"]
    Update --> Delete["8. Delete Stack (when done)<br/>aws cloudformation delete-stack"]
    
    style Start fill:#44ff44,stroke:#232F3E,color:#000
    style Write fill:#FFD700,stroke:#232F3E,color:#000
    style Validate fill:#FFD700,stroke:#232F3E,color:#000
    style Create fill:#FF9900,stroke:#232F3E,color:#000
    style Monitor fill:#FFD700,stroke:#232F3E,color:#000
    style Complete fill:#44ff44,stroke:#232F3E,color:#000
    style Failed fill:#ff4444,stroke:#fff,color:#fff
    style Use fill:#FFD700,stroke:#232F3E,color:#000
    style Update fill:#FFD700,stroke:#232F3E,color:#000
    style Delete fill:#ff4444,stroke:#fff,color:#fff
```

---

### Example 1: Simple S3 Bucket

**template.yaml:**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: My First CloudFormation Stack - Creates an S3 Bucket

Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-cloudformation-demo-12345
```

**Create the stack:**
```bash
aws cloudformation create-stack \
  --stack-name my-first-stack \
  --template-body file://template.yaml
```

**Monitor progress:**
```bash
aws cloudformation describe-stacks \
  --stack-name my-first-stack \
  --query 'Stacks[0].StackStatus'
```

**Wait for completion:**
```bash
aws cloudformation wait stack-create-complete \
  --stack-name my-first-stack
```

---

### Example 2: S3 Bucket with Versioning

**template.yaml:**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: S3 Bucket with Versioning Enabled

Resources:
  MyVersionedBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-versioned-bucket-12345
      VersioningConfiguration:
        Status: Enabled
      Tags:
        - Key: Environment
          Value: Development
        - Key: ManagedBy
          Value: CloudFormation

Outputs:
  BucketName:
    Description: Name of the S3 bucket
    Value: !Ref MyVersionedBucket
  
  BucketArn:
    Description: ARN of the S3 bucket
    Value: !GetAtt MyVersionedBucket.Arn
```

**Create stack:**
```bash
aws cloudformation create-stack \
  --stack-name versioned-bucket-stack \
  --template-body file://template.yaml
```

---

### Example 3: Parameterized Template

**template.yaml:**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Parameterized S3 Bucket Template

Parameters:
  BucketName:
    Type: String
    Description: Name of the S3 bucket
    MinLength: 3
    MaxLength: 63
    AllowedPattern: ^[a-z0-9][a-z0-9-]*[a-z0-9]$
    ConstraintDescription: Bucket name must be lowercase and hyphen-separated
  
  EnableVersioning:
    Type: String
    Description: Enable versioning?
    Default: Enabled
    AllowedValues:
      - Enabled
      - Suspended

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName
      VersioningConfiguration:
        Status: !Ref EnableVersioning

Outputs:
  BucketName:
    Description: Name of the created bucket
    Value: !Ref MyBucket
    Export:
      Name: !Sub ${AWS::StackName}-BucketName
```

**Create with parameters:**
```bash
aws cloudformation create-stack \
  --stack-name param-bucket-stack \
  --template-body file://template.yaml \
  --parameters \
    ParameterKey=BucketName,ParameterValue=my-param-bucket-999 \
    ParameterKey=EnableVersioning,ParameterValue=Enabled
```

---

### Example 4: EC2 Instance with Security Group

**template.yaml:**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: EC2 Instance with Security Group

Parameters:
  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: EC2 Key Pair for SSH access
  
  InstanceType:
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t2.small
      - t2.medium
    Description: EC2 instance type

Resources:
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow SSH and HTTP
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      KeyName: !Ref KeyName
      ImageId: ami-0c55b159cbfafe1f0  # Amazon Linux 2 (update for your region)
      SecurityGroupIds:
        - !Ref MySecurityGroup
      Tags:
        - Key: Name
          Value: CloudFormation-EC2

Outputs:
  InstanceId:
    Description: Instance ID
    Value: !Ref MyEC2Instance
  
  PublicIP:
    Description: Public IP address
    Value: !GetAtt MyEC2Instance.PublicIp
  
  SecurityGroupId:
    Description: Security Group ID
    Value: !Ref MySecurityGroup
```

**Create:**
```bash
aws cloudformation create-stack \
  --stack-name ec2-stack \
  --template-body file://template.yaml \
  --parameters \
    ParameterKey=KeyName,ParameterValue=my-key-pair \
    ParameterKey=InstanceType,ParameterValue=t2.micro
```

---

### Updating a Stack

**Scenario:** You want to add a tag to your S3 bucket.

**Updated template.yaml:**
```yaml
Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-cloudformation-demo-12345
      Tags:
        - Key: Environment
          Value: Production
```

**Update the stack:**
```bash
aws cloudformation update-stack \
  --stack-name my-first-stack \
  --template-body file://template.yaml
```

**What CloudFormation does:**
1. Compares current stack with new template
2. Identifies changes needed
3. Applies changes (some require replacement, some don't)
4. Reports success or failure

**Check update status:**
```bash
aws cloudformation describe-stacks \
  --stack-name my-first-stack \
  --query 'Stacks[0].StackStatus'
```

---

### Deleting a Stack

```bash
aws cloudformation delete-stack \
  --stack-name my-first-stack
```

**Wait for deletion:**
```bash
aws cloudformation wait stack-delete-complete \
  --stack-name my-first-stack
```

**What gets deleted:**
- All resources created by the stack
- Stack itself
- Stack events (after retention period)

**Exception:** Resources with `DeletionPolicy: Retain` are preserved.

---

## CloudFormation Best Practices

### 1. Use Parameters for Flexibility

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - prod

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub my-bucket-${Environment}
```

### 2. Add Meaningful Descriptions

```yaml
Description: >
  This template creates a web server infrastructure including:
  - EC2 instance with Apache
  - Security group allowing HTTP/HTTPS
  - Elastic IP for static addressing
```

### 3. Use Outputs for Cross-Stack References

```yaml
Outputs:
  VPCId:
    Description: VPC ID
    Value: !Ref MyVPC
    Export:
      Name: !Sub ${AWS::StackName}-VPC
```

**Use in another stack:**
```yaml
Resources:
  MySubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !ImportValue my-network-stack-VPC
```

### 4. Implement DeletionPolicy

```yaml
Resources:
  ImportantBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain  # Don't delete when stack is deleted
```

**Options:**
- `Delete` (default) - Delete resource with stack
- `Retain` - Keep resource when stack deleted
- `Snapshot` - Create snapshot before deletion (RDS, EBS)

### 5. Use Tags Consistently

```yaml
Resources:
  MyResource:
    Type: AWS::S3::Bucket
    Properties:
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation
        - Key: CostCenter
          Value: Engineering
```

### 6. Validate Before Creating

```bash
# Always validate first
aws cloudformation validate-template \
  --template-body file://template.yaml

# Then create
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml
```

---

## CLI vs CloudFormation vs Terraform

### When to Use Each

```mermaid
graph TB
    Decision{"What do you need?"}
    
    Decision -->|"Quick one-time task"| CLI["Use AWS CLI<br/>Fast, imperative"]
    Decision -->|"Repeatable AWS infrastructure"| CF["Use CloudFormation<br/>AWS-native, declarative"]
    Decision -->|"Multi-cloud deployment"| TF["Use Terraform<br/>Cloud-agnostic"]
    Decision -->|"Learning AWS"| Console["Use Console<br/>Visual, educational"]
    
    style Decision fill:#FF9900,stroke:#232F3E,color:#000
    style CLI fill:#FFD700,stroke:#232F3E,color:#000
    style CF fill:#FFD700,stroke:#232F3E,color:#000
    style TF fill:#A9A9A9,stroke:#232F3E,color:#000
    style Console fill:#FFD700,stroke:#232F3E,color:#000
```

### Detailed Comparison

| Feature | AWS CLI | CloudFormation | Terraform |
|---------|---------|----------------|-----------|
| **Type** | Imperative | Declarative | Declarative |
| **Format** | Commands | YAML/JSON | HCL |
| **Cloud Support** | AWS only | AWS only | Multi-cloud |
| **State Management** | None | Automatic | Explicit state file |
| **Learning Curve** | Easy | Moderate | Moderate-High |
| **Version Control** | Scripts | Templates | Templates |
| **Drift Detection** | No | Yes | Yes |
| **Cost** | Free | Free | Free (OSS) |

### CLI + CloudFormation = Powerful Combo

```mermaid
graph LR
    Template["Write<br/>template.yaml"] --> Validate["Validate<br/>aws cloudformation<br/>validate-template"]
    Validate --> Create["Create Stack<br/>aws cloudformation<br/>create-stack"]
    Create --> Monitor["Monitor<br/>aws cloudformation<br/>describe-stack-events"]
    
    style Template fill:#FFD700,stroke:#232F3E,color:#000
    style Validate fill:#FFD700,stroke:#232F3E,color:#000
    style Create fill:#FF9900,stroke:#232F3E,color:#000
    style Monitor fill:#FFD700,stroke:#232F3E,color:#000
```

**You can use AWS CLI to manage CloudFormation stacks!**

---

## Troubleshooting

### Issue 1: Template Validation Fails

**Error:**
```
An error occurred (ValidationError) when calling the ValidateTemplate operation: 
Template format error: YAML not well-formed
```

**Solution:**
- Check YAML indentation (use spaces, not tabs)
- Validate YAML syntax with online tool
- Check for missing colons or quotes

**Example:**
```yaml
# ❌ Wrong - missing colon
Resources
  MyBucket:
    Type: AWS::S3::Bucket

# ✅ Correct
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
```

---

### Issue 2: Stack Creation Fails

**Check events:**
```bash
aws cloudformation describe-stack-events \
  --stack-name my-stack \
  --max-items 20
```

**Common causes:**

| Error | Cause | Solution |
|-------|-------|----------|
| `BucketAlreadyExists` | S3 name not unique | Use unique bucket name |
| `InsufficientCapabilities` | Missing IAM permissions | Add `--capabilities CAPABILITY_IAM` |
| `LimitExceeded` | AWS service limit reached | Request limit increase |
| `InvalidParameterValue` | Wrong parameter value | Check parameter constraints |

---

### Issue 3: AWS CLI Authentication Fails

**Error:**
```
An error occurred (InvalidClientTokenId) when calling the DescribeInstances operation: 
The security token included in the request is invalid.
```

**Solutions:**
```bash
# 1. Check credentials
aws configure list

# 2. Verify identity
aws sts get-caller-identity

# 3. Reconfigure
aws configure

# 4. Check for profile
aws s3 ls --profile my-profile
```

---

### Issue 4: Stack Stuck in CREATE_IN_PROGRESS

**Possible causes:**
- Resource creation timeout
- Dependency waiting (e.g., EC2 waiting for networking)
- Service issue

**What to do:**
```bash
# 1. Check events
aws cloudformation describe-stack-events \
  --stack-name my-stack

# 2. Wait (can take 10-30 minutes for some resources)
aws cloudformation wait stack-create-complete \
  --stack-name my-stack

# 3. If truly stuck, delete and retry
aws cloudformation delete-stack --stack-name my-stack
```

---

## Summary

### Key Concepts

```mermaid
graph TB
    Summary["AWS Infrastructure Management"]
    
    Summary --> M1["Console<br/>Visual, good for learning"]
    Summary --> M2["CLI<br/>Commands, good for automation"]
    Summary --> M3["CloudFormation<br/>Templates, good for repeatability"]
    
    M2 --> Use1["Quick tasks<br/>Scripts<br/>CI/CD pipelines"]
    M3 --> Use2["Version-controlled infrastructure<br/>Multi-environment deployments<br/>Disaster recovery"]
    
    style Summary fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style M1 fill:#FFD700,stroke:#232F3E,color:#000
    style M2 fill:#FFD700,stroke:#232F3E,color:#000
    style M3 fill:#FFD700,stroke:#232F3E,color:#000
    style Use1 fill:#1B3B6F,stroke:#fff,color:#fff
    style Use2 fill:#1B3B6F,stroke:#fff,color:#fff
```

### Remember

**AWS CLI:**
- Uses commands to interact with AWS
- Great for automation and scripting
- Syntax: `aws <service> <operation> [options]`

**CloudFormation:**
- Infrastructure as Code (IaC)
- Templates define resources
- Stacks manage resources as a unit
- Declarative - describe what you want

**Key Difference:**
- **CLI**: Imperative (tell AWS HOW to do it)
- **CloudFormation**: Declarative (tell AWS WHAT you want)

### Learning Path

```mermaid
graph LR
    A["1. Console<br/>Learn services visually"] --> B["2. AWS CLI<br/>Automate operations"]
    B --> C["3. CloudFormation<br/>Infrastructure as Code"]
    C --> D["4. Advanced<br/>Cross-stack refs<br/>Nested stacks"]
    
    style A fill:#FFD700,stroke:#232F3E,color:#000
    style B fill:#FFD700,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#44ff44,stroke:#232F3E,color:#000
```

### Practice Exercise

**Goal:** Create an S3 bucket using all three methods

1. **Console:** Click through the UI
2. **CLI:** `aws s3 mb s3://my-cli-bucket-123`
3. **CloudFormation:** Write template.yaml and create stack

This will solidify your understanding of each approach!

---

## Additional Resources

### AWS Documentation
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/)
- [CloudFormation User Guide](https://docs.aws.amazon.com/cloudformation/)
- [CloudFormation Template Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-reference.html)

### Quick Reference Commands

```bash
# CLI Configuration
aws configure
aws configure --profile myprofile
aws sts get-caller-identity

# S3 Operations
aws s3 ls
aws s3 mb s3://bucket-name
aws s3 cp file.txt s3://bucket-name/
aws s3 sync ./folder s3://bucket-name/

# EC2 Operations
aws ec2 describe-instances
aws ec2 start-instances --instance-ids i-xxx
aws ec2 stop-instances --instance-ids i-xxx

# CloudFormation Operations
aws cloudformation validate-template --template-body file://template.yaml
aws cloudformation create-stack --stack-name my-stack --template-body file://template.yaml
aws cloudformation describe-stacks --stack-name my-stack
aws cloudformation describe-stack-events --stack-name my-stack
aws cloudformation update-stack --stack-name my-stack --template-body file://template.yaml
aws cloudformation delete-stack --stack-name my-stack
```

---

**Last Updated:** 2024
**Version:** 1.0

**Topics Covered:**
- ✅ AWS CLI configuration and 15 essential commands
- ✅ CloudFormation concepts: templates, stacks, resources
- ✅ Creating, updating, and deleting stacks
- ✅ Real-world examples and best practices
- ✅ Troubleshooting common issues
