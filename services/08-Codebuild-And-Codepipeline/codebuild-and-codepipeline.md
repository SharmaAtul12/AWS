# AWS CodeBuild + CodePipeline - Complete CI/CD Guide

## Table of Contents
1. [What is CI/CD?](#what-is-cicd)
2. [AWS CodePipeline Overview](#aws-codepipeline-overview)
3. [AWS CodeBuild Overview](#aws-codebuild-overview)
4. [How They Work Together](#how-they-work-together)
5. [Practical Project: Static Website Deployment](#practical-project-static-website-deployment)
6. [Understanding buildspec.yml](#understanding-buildspecyml)
7. [Other AWS CI/CD Services](#other-aws-cicd-services)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)

---

## What is CI/CD?

**CI/CD** stands for **Continuous Integration** and **Continuous Delivery/Deployment**.

```mermaid
graph LR
    A["<span style='color: black;'>👨‍💻 Developer<br/>Writes Code</span>"] --> B["<span style='color: black;'>📤 Push to Git<br/>Commit Changes</span>"]
    B --> C["<span style='color: black;'>🔍 CI - Continuous Integration<br/>Build & Test Automatically</span>"]
    C --> D["<span style='color: black;'>🚀 CD - Continuous Delivery<br/>Deploy Automatically</span>"]
    D --> E["<span style='color: black;'>🌐 Production<br/>Live Application</span>"]
    
    style A fill:#1B3B6F,stroke:#fff,color:#fff
    style B fill:#FF9900,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#FFD700,stroke:#232F3E,color:#000
    style E fill:#44ff44,stroke:#232F3E,color:#000
```

### Understanding CI/CD

**Continuous Integration (CI):**
- Developers push code to a repository (GitHub, CodeCommit)
- Automated system detects changes
- Code is automatically built and tested
- Issues are identified early

**Continuous Delivery/Deployment (CD):**
- After successful build and tests
- Code is automatically deployed to staging/production
- Reduces manual deployment effort
- Faster release cycles

### Without CI/CD vs With CI/CD

```mermaid
graph TB
    subgraph Without["<span style='color: black;'>❌ Without CI/CD - Manual Process</span>"]
        M1["<span style='color: black;'>Write Code</span>"] --> M2["<span style='color: black;'>Manual Build</span>"]
        M2 --> M3["<span style='color: black;'>Manual Tests</span>"]
        M3 --> M4["<span style='color: black;'>Manual Upload to S3</span>"]
        M4 --> M5["<span style='color: black;'>Hope Nothing Broke!</span>"]
    end
    
    subgraph With["<span style='color: black;'>✅ With CI/CD - Automated</span>"]
        A1["<span style='color: black;'>Write Code</span>"] --> A2["<span style='color: black;'>Push to GitHub</span>"]
        A2 --> A3["<span style='color: black;'>Everything Automatic!</span>"]
        A3 --> A4["<span style='color: black;'>Live Website Updated</span>"]
    end
    
    style Without fill:#ff4444,stroke:#232F3E,stroke-width:2px
    style With fill:#44ff44,stroke:#232F3E,stroke-width:2px
    style M1 fill:#ffa500,stroke:#232F3E,color:#000
    style M2 fill:#ffa500,stroke:#232F3E,color:#000
    style M3 fill:#ffa500,stroke:#232F3E,color:#000
    style M4 fill:#ffa500,stroke:#232F3E,color:#000
    style M5 fill:#ffa500,stroke:#232F3E,color:#000
    style A1 fill:#FFD700,stroke:#232F3E,color:#000
    style A2 fill:#FFD700,stroke:#232F3E,color:#000
    style A3 fill:#FFD700,stroke:#232F3E,color:#000
    style A4 fill:#FFD700,stroke:#232F3E,color:#000
```

---

## AWS CodePipeline Overview

**AWS CodePipeline** is a fully managed CI/CD service that automates the build, test, and deployment phases of your release process.

### Think of CodePipeline as the Orchestra Conductor

```mermaid
graph TB
    Conductor["<span style='color: black;'>🎼 CodePipeline<br/>The Conductor</span>"]
    
    Conductor --> Stage1["<span style='color: black;'>🎻 Source Stage<br/>Get code from GitHub</span>"]
    Conductor --> Stage2["<span style='color: black;'>🎺 Build Stage<br/>CodeBuild compiles code</span>"]
    Conductor --> Stage3["<span style='color: black;'>🎹 Test Stage<br/>Run automated tests</span>"]
    Conductor --> Stage4["<span style='color: black;'>🎸 Deploy Stage<br/>Deploy to S3/EC2/etc</span>"]
    
    style Conductor fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Stage1 fill:#FFD700,stroke:#232F3E,color:#000
    style Stage2 fill:#FFD700,stroke:#232F3E,color:#000
    style Stage3 fill:#FFD700,stroke:#232F3E,color:#000
    style Stage4 fill:#FFD700,stroke:#232F3E,color:#000
```

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Role** | Orchestrator/Coordinator |
| **What it does** | Manages the entire workflow |
| **Stages** | Source → Build → Test → Deploy |
| **Trigger** | Automatically detects code changes |
| **Integrations** | GitHub, CodeCommit, CodeBuild, CodeDeploy, S3, EC2, Lambda, ECS |

### CodePipeline Components

```mermaid
graph TB
    Pipeline["<span style='color: black;'>📦 CodePipeline</span>"]
    
    Pipeline --> Stages["<span style='color: black;'>Stages<br/>Logical divisions</span>"]
    Pipeline --> Actions["<span style='color: black;'>Actions<br/>Tasks within stages</span>"]
    Pipeline --> Transitions["<span style='color: black;'>Transitions<br/>Flow between stages</span>"]
    Pipeline --> Artifacts["<span style='color: black;'>Artifacts<br/>Data passed between stages</span>"]
    
    style Pipeline fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Stages fill:#FFD700,stroke:#232F3E,color:#000
    style Actions fill:#FFD700,stroke:#232F3E,color:#000
    style Transitions fill:#FFD700,stroke:#232F3E,color:#000
    style Artifacts fill:#FFD700,stroke:#232F3E,color:#000
```

**Important:** CodePipeline doesn't build or deploy by itself. It coordinates other AWS services to do the work.

---

## AWS CodeBuild Overview

**AWS CodeBuild** is a fully managed build service that compiles source code, runs tests, and produces deployable artifacts.

### Think of CodeBuild as the Construction Worker

```mermaid
graph LR
    Input["<span style='color: black;'>📥 Input<br/>Source Code</span>"] --> CodeBuild["<span style='color: black;'>🔨 CodeBuild<br/>The Builder</span>"]
    CodeBuild --> Output["<span style='color: black;'>📦 Output<br/>Build Artifacts</span>"]
    
    CodeBuild --> Install["<span style='color: black;'>Install Dependencies</span>"]
    CodeBuild --> Build["<span style='color: black;'>Compile/Build</span>"]
    CodeBuild --> Test["<span style='color: black;'>Run Tests</span>"]
    CodeBuild --> Package["<span style='color: black;'>Package Output</span>"]
    
    style Input fill:#1B3B6F,stroke:#fff,color:#fff
    style CodeBuild fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Output fill:#44ff44,stroke:#232F3E,color:#000
    style Install fill:#FFD700,stroke:#232F3E,color:#000
    style Build fill:#FFD700,stroke:#232F3E,color:#000
    style Test fill:#FFD700,stroke:#232F3E,color:#000
    style Package fill:#FFD700,stroke:#232F3E,color:#000
```

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Role** | Builder/Worker |
| **What it does** | Compiles code, runs tests, produces artifacts |
| **Configuration** | buildspec.yml or inline commands |
| **Environment** | Managed build environments (Ubuntu, Amazon Linux, Windows) |
| **Pricing** | Pay per build minute |

### CodeBuild Process

```mermaid
sequenceDiagram
    participant Pipeline as CodePipeline
    participant Build as CodeBuild
    participant Env as Build Environment
    participant Buildspec as buildspec.yml
    
    Pipeline->>Build: Start build with source artifact
    Build->>Env: Provision build environment
    Env->>Buildspec: Read build instructions
    
    loop Build Phases
        Buildspec->>Env: Execute install commands
        Buildspec->>Env: Execute pre_build commands
        Buildspec->>Env: Execute build commands
        Buildspec->>Env: Execute post_build commands
    end
    
    Env->>Build: Collect artifacts
    Build->>Pipeline: Return build artifacts
    Env->>Env: Terminate environment
```

---

## How They Work Together

### The Perfect Partnership

```mermaid
graph TB
    subgraph Relationship["<span style='color: black;'>🤝 CodePipeline + CodeBuild</span>"]
        CP["<span style='color: black;'>CodePipeline<br/>Manager</span>"]
        CB["<span style='color: black;'>CodeBuild<br/>Worker</span>"]
        
        CP -->|"When to build"| CB
        CP -->|"What to build"| CB
        CB -->|"Build complete"| CP
        CB -->|"Build artifacts"| CP
    end
    
    style Relationship fill:#232F3E,stroke:#FF9900,stroke-width:3px
    style CP fill:#FF9900,stroke:#232F3E,color:#000
    style CB fill:#FFD700,stroke:#232F3E,color:#000
```

### Complete Workflow Example

```mermaid
graph TB
    Dev["<span style='color: black;'>👨‍💻 Developer</span>"]
    
    subgraph GitHub["<span style='color: black;'>GitHub Repository</span>"]
        Code["<span style='color: black;'>Source Code<br/>index.html, style.css</span>"]
    end
    
    subgraph Pipeline["<span style='color: black;'>AWS CodePipeline</span>"]
        Source["<span style='color: black;'>Source Stage<br/>Fetch from GitHub</span>"]
        Build["<span style='color: black;'>Build Stage<br/>Invoke CodeBuild</span>"]
        Deploy["<span style='color: black;'>Deploy Stage<br/>Upload to S3</span>"]
    end
    
    subgraph CodeBuild["<span style='color: black;'>AWS CodeBuild</span>"]
        BuildEnv["<span style='color: black;'>Build Environment</span>"]
        Buildspec["<span style='color: black;'>buildspec.yml</span>"]
        Artifacts["<span style='color: black;'>Build Artifacts</span>"]
    end
    
    subgraph S3["<span style='color: black;'>Amazon S3</span>"]
        Website["<span style='color: black;'>Static Website<br/>Live!</span>"]
    end
    
    Dev -->|"Push code"| Code
    Code -->|"Webhook trigger"| Source
    Source --> Build
    Build --> BuildEnv
    BuildEnv --> Buildspec
    Buildspec --> Artifacts
    Artifacts --> Deploy
    Deploy --> Website
    
    style Dev fill:#1B3B6F,stroke:#fff,color:#fff
    style GitHub fill:#232F3E,stroke:#fff,stroke-width:2px
    style Pipeline fill:#FF9900,stroke:#232F3E,stroke-width:2px
    style CodeBuild fill:#FFD700,stroke:#232F3E,stroke-width:2px
    style S3 fill:#44ff44,stroke:#232F3E,stroke-width:2px
    style Code fill:#1B3B6F,stroke:#fff,color:#fff
    style Source fill:#1B3B6F,stroke:#fff,color:#fff
    style Build fill:#1B3B6F,stroke:#fff,color:#fff
    style Deploy fill:#1B3B6F,stroke:#fff,color:#fff
    style BuildEnv fill:#ffa500,stroke:#232F3E,color:#000
    style Buildspec fill:#ffa500,stroke:#232F3E,color:#000
    style Artifacts fill:#ffa500,stroke:#232F3E,color:#000
    style Website fill:#232F3E,stroke:#fff,color:#fff
```

### Comparison Table

| Aspect | CodePipeline | CodeBuild |
|--------|-------------|-----------|
| **Purpose** | Automates workflow | Builds and tests code |
| **Role** | Coordinator/Orchestrator | Worker/Executor |
| **Fetches source** | Yes (from GitHub, CodeCommit, S3) | Receives from Pipeline |
| **Builds code** | No | ✅ Yes |
| **Runs tests** | Orchestrates testing | ✅ Executes tests |
| **Deploys** | Orchestrates deployment | No (not primary purpose) |
| **Configuration** | Pipeline definition (JSON/YAML) | buildspec.yml |

---

## Practical Project: Static Website Deployment

Let's implement a complete CI/CD pipeline for deploying a static website to S3.

### Project Architecture

```mermaid
graph TB
    User["<span style='color: black;'>👨‍💻 You (Developer)</span>"]
    
    subgraph Setup["<span style='color: black;'>⚙️ One-Time Setup</span>"]
        S1["<span style='color: black;'>1. Create GitHub Repo</span>"]
        S2["<span style='color: black;'>2. Connect GitHub to AWS</span>"]
        S3["<span style='color: black;'>3. Create CodeBuild Project</span>"]
        S4["<span style='color: black;'>4. Create CodePipeline</span>"]
        S5["<span style='color: black;'>5. Create S3 Bucket</span>"]
    end
    
    subgraph Runtime["<span style='color: black;'>🔄 Automatic (Every Push)</span>"]
        R1["<span style='color: black;'>Push Code to GitHub</span>"]
        R2["<span style='color: black;'>Pipeline Detects Change</span>"]
        R3["<span style='color: black;'>Source: Fetch Code</span>"]
        R4["<span style='color: black;'>Build: CodeBuild Runs</span>"]
        R5["<span style='color: black;'>Deploy: Upload to S3</span>"]
        R6["<span style='color: black;'>Website Updated!</span>"]
    end
    
    User --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    
    S5 -.->|"After setup"| R1
    R1 --> R2
    R2 --> R3
    R3 --> R4
    R4 --> R5
    R5 --> R6
    R6 -.->|"Make changes"| R1
    
    style Setup fill:#232F3E,stroke:#FF9900,stroke-width:2px
    style Runtime fill:#1a1a2e,stroke:#FFD700,stroke-width:2px
    style User fill:#1B3B6F,stroke:#fff,color:#fff
    style R6 fill:#44ff44,stroke:#232F3E,color:#000
```

---

### Step 1: Create GitHub Repository

**What you did:**
Created a repository: `AWS-Project-1--S3-Codebuild-Codepipeline-`

**Repository structure:**
```
AWS-Project-1--S3-Codebuild-Codepipeline-/
├── index.html
├── style.css
├── script.js (if any)
├── assets/
│   └── images/
└── buildspec.yml
```

**Purpose:** Store your website source code.

---

### Step 2: Connect GitHub to AWS

**What you did:**
Created a connection using AWS CodeConnections (formerly CodeStar Connections).

```mermaid
sequenceDiagram
    participant You as You
    participant AWS as AWS Console
    participant GitHub as GitHub
    
    You->>AWS: Create CodeConnection
    AWS->>GitHub: Request authorization
    GitHub->>You: Show authorization page
    You->>GitHub: Grant access to repos
    GitHub->>AWS: Return authorization
    AWS->>You: Connection created ConnectionArn
    
    Note over AWS,GitHub: AWS can now access your GitHub repos
```

**Connection Details:**
```yaml
ConnectionArn: arn:aws:codeconnections:ap-southeast-2:808943963098:connection/ae20b89b-f80a-4dfa-8026-788f250632f7
Repository: SharmaAtul12/AWS-Project-1--S3-Codebuild-Codepipeline-
Branch: main
```

**Why this is needed:**
- AWS needs permission to read your GitHub repository
- Secure OAuth-based authentication
- No need to store GitHub credentials in AWS

---

### Step 3: Create CodeBuild Project

**Configuration:**
```yaml
Project name: first-codebuild
Source: GitHub (via CodeConnection)
Environment:
  Type: Managed image
  Operating system: Ubuntu
  Runtime: Standard
  Image: aws/codebuild/standard:7.0
Buildspec: Use buildspec.yml from source
Artifacts:
  Type: No artifacts (Pipeline will handle)
```

**What CodeBuild does:**

```mermaid
graph LR
    A["<span style='color: black;'>Receive<br/>Source Code</span>"] --> B["<span style='color: black;'>Read<br/>buildspec.yml</span>"]
    B --> C["<span style='color: black;'>Execute<br/>Build Commands</span>"]
    C --> D["<span style='color: black;'>Generate<br/>Artifacts</span>"]
    D --> E["<span style='color: black;'>Return to<br/>Pipeline</span>"]
    
    style A fill:#1B3B6F,stroke:#fff,color:#fff
    style B fill:#FF9900,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#FFD700,stroke:#232F3E,color:#000
    style E fill:#44ff44,stroke:#232F3E,color:#000
```

---

### Step 4: Create CodePipeline

#### Pipeline Settings

**Configuration from your screenshot:**

```yaml
Pipeline name: first-pipeline
Pipeline type: V2
Execution mode: QUEUED
Artifact location: New S3 bucket (auto-created)
Service role: AWSCodePipelineServiceRole-ap-southeast-2-first-pipeline
```

**Understanding Execution Mode: QUEUED**

```mermaid
graph TB
    subgraph Queue["<span style='color: black;'>QUEUED Mode</span>"]
        P1["<span style='color: black;'>Push 1<br/>9:00 AM</span>"] --> Exec1["<span style='color: black;'>Execution 1<br/>Running</span>"]
        P2["<span style='color: black;'>Push 2<br/>9:01 AM</span>"] --> Q1["<span style='color: black;'>Queued<br/>Waiting</span>"]
        P3["<span style='color: black;'>Push 3<br/>9:02 AM</span>"] --> Q2["<span style='color: black;'>Queued<br/>Waiting</span>"]
        
        Exec1 --> Done1["<span style='color: black;'>Complete</span>"]
        Done1 --> Exec2["<span style='color: black;'>Execution 2<br/>Now Running</span>"]
    end
    
    style Queue fill:#232F3E,stroke:#FF9900,stroke-width:2px
    style Exec1 fill:#FFD700,stroke:#232F3E,color:#000
    style Q1 fill:#ffa500,stroke:#232F3E,color:#000
    style Q2 fill:#ffa500,stroke:#232F3E,color:#000
    style Exec2 fill:#FFD700,stroke:#232F3E,color:#000
```

**Benefits:**
- Prevents multiple simultaneous executions
- Maintains deployment order
- Avoids race conditions

---

#### Stage 1: Source Stage

**Configuration from your screenshot:**

```yaml
Source action provider: GitHub (via GitHub App)
OutputArtifactFormat: CODE_ZIP
DetectChanges: true
ConnectionArn: arn:aws:codeconnections:...
FullRepositoryId: SharmaAtul12/AWS-Project-1--S3-Codebuild-Codepipeline-
Default branch: main
Enable automatic retry on stage failure: Enabled
Trigger type: No filter
```

**What CODE_ZIP means:**

```mermaid
graph LR
    GitHub["<span style='color: black;'>GitHub Repo<br/>index.html<br/>style.css<br/>buildspec.yml</span>"] --> Zip["<span style='color: black;'>Pipeline Creates<br/>SourceArtifact.zip</span>"]
    Zip --> S3["<span style='color: black;'>Stored in<br/>Artifact S3 Bucket</span>"]
    S3 --> Build["<span style='color: black;'>Passed to<br/>Build Stage</span>"]
    
    style GitHub fill:#1B3B6F,stroke:#fff,color:#fff
    style Zip fill:#FF9900,stroke:#232F3E,color:#000
    style S3 fill:#FFD700,stroke:#232F3E,color:#000
    style Build fill:#44ff44,stroke:#232F3E,color:#000
```

**DetectChanges: true**

This is crucial! It enables automatic pipeline execution.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as GitHub
    participant Webhook as GitHub Webhook
    participant Pipeline as CodePipeline
    
    Dev->>Git: git push origin main
    Git->>Webhook: Push event detected
    Webhook->>Pipeline: Trigger notification
    Pipeline->>Pipeline: Start new execution
    Pipeline->>Git: Fetch latest code
    
    Note over Pipeline: Source stage begins
```

---

#### Stage 2: Build Stage

**Configuration from your screenshot:**

```yaml
Build action provider: AWS CodeBuild
Project Name: first-codebuild
Commands: - (uses buildspec.yml)
Enable automatic retry on stage failure: Enabled
```

**What happens in this stage:**

```mermaid
graph TB
    Input["<span style='color: black;'>Input<br/>SourceArtifact.zip</span>"] --> CB["<span style='color: black;'>CodeBuild<br/>first-codebuild</span>"]
    
    CB --> Extract["<span style='color: black;'>Extract source</span>"]
    Extract --> Read["<span style='color: black;'>Read buildspec.yml</span>"]
    Read --> Execute["<span style='color: black;'>Execute commands</span>"]
    Execute --> Collect["<span style='color: black;'>Collect artifacts</span>"]
    Collect --> Output["<span style='color: black;'>Output<br/>BuildArtifact</span>"]
    
    style Input fill:#1B3B6F,stroke:#fff,color:#fff
    style CB fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style Extract fill:#FFD700,stroke:#232F3E,color:#000
    style Read fill:#FFD700,stroke:#232F3E,color:#000
    style Execute fill:#FFD700,stroke:#232F3E,color:#000
    style Collect fill:#FFD700,stroke:#232F3E,color:#000
    style Output fill:#44ff44,stroke:#232F3E,color:#000
```

---

#### Stage 3: Deploy Stage

**Configuration from your screenshot:**

```yaml
Deploy action provider: Amazon S3
Extract: true
BucketName: my-bucket-atul-123
Configure automatic rollback on stage failure: Enabled
Enable automatic retry on stage failure: Disabled
```

**Extract: true - Very Important!**

```mermaid
graph TB
    subgraph Before["<span style='color: black;'>Extract: false</span>"]
        B1["<span style='color: black;'>S3 Bucket<br/>my-bucket-atul-123/</span>"]
        B2["<span style='color: black;'>BuildArtifact.zip<br/>(ZIP file)</span>"]
        B1 --> B2
        B3["<span style='color: black;'>❌ Users download ZIP<br/>Website doesn't work!</span>"]
        B2 --> B3
    end
    
    subgraph After["<span style='color: black;'>Extract: true</span>"]
        A1["<span style='color: black;'>S3 Bucket<br/>my-bucket-atul-123/</span>"]
        A2["<span style='color: black;'>index.html</span>"]
        A3["<span style='color: black;'>style.css</span>"]
        A4["<span style='color: black;'>script.js</span>"]
        A1 --> A2
        A1 --> A3
        A1 --> A4
        A5["<span style='color: black;'>✅ Website works!<br/>Files directly accessible</span>"]
        A4 --> A5
    end
    
    style Before fill:#ff4444,stroke:#232F3E,stroke-width:2px
    style After fill:#44ff44,stroke:#232F3E,stroke-width:2px
    style B3 fill:#ffa500,stroke:#232F3E,color:#000
    style A5 fill:#FFD700,stroke:#232F3E,color:#000
```

**Two Different S3 Buckets:**

```mermaid
graph TB
    Pipeline["<span style='color: black;'>CodePipeline</span>"]
    
    subgraph Bucket1["<span style='color: black;'>Artifact S3 Bucket</span>"]
        A1["<span style='color: black;'>Auto-created<br/>codepipeline-ap-southeast-2-xxx</span>"]
        A2["<span style='color: black;'>Stores intermediate artifacts</span>"]
        A3["<span style='color: black;'>SourceArtifact.zip</span>"]
        A4["<span style='color: black;'>BuildArtifact.zip</span>"]
    end
    
    subgraph Bucket2["<span style='color: black;'>Website S3 Bucket</span>"]
        W1["<span style='color: black;'>Your bucket<br/>my-bucket-atul-123</span>"]
        W2["<span style='color: black;'>Hosts the website</span>"]
        W3["<span style='color: black;'>index.html</span>"]
        W4["<span style='color: black;'>style.css</span>"]
    end
    
    Pipeline --> Bucket1
    Pipeline --> Bucket2
    
    style Pipeline fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#000
    style Bucket1 fill:#232F3E,stroke:#FFD700,stroke-width:2px
    style Bucket2 fill:#1a1a2e,stroke:#44ff44,stroke-width:2px
    style A1 fill:#ffa500,stroke:#232F3E,color:#000
    style A2 fill:#ffa500,stroke:#232F3E,color:#000
    style W1 fill:#FFD700,stroke:#232F3E,color:#000
    style W2 fill:#FFD700,stroke:#232F3E,color:#000
```

| Bucket | Purpose | Created By | Contains |
|--------|---------|------------|----------|
| **codepipeline-ap-southeast-2-xxx** | Artifact storage | CodePipeline (auto) | Zipped artifacts |
| **my-bucket-atul-123** | Website hosting | You | Extracted website files |

---

### Step 5: Pipeline Created Successfully!

**Your final pipeline visualization:**

```mermaid
graph LR
    Source["<span style='color: black;'>✅ Source<br/>GitHub (via GitHub App)<br/>All actions succeeded</span>"]
    Build["<span style='color: black;'>✅ Build<br/>AWS CodeBuild<br/>All actions succeeded</span>"]
    Deploy["<span style='color: black;'>✅ Deploy<br/>Amazon S3<br/>All actions succeeded</span>"]
    
    Source -->|"SourceArtifact"| Build
    Build -->|"BuildArtifact"| Deploy
    
    style Source fill:#44ff44,stroke:#232F3E,stroke-width:2px,color:#000
    style Build fill:#44ff44,stroke:#232F3E,stroke-width:2px,color:#000
    style Deploy fill:#44ff44,stroke:#232F3E,stroke-width:2px,color:#000
```

**Pipeline execution details:**
```
Execution ID: 58ebcfaf-6f97-4862-ad95-74c3cfe0c8f8
Trigger: c54ff148 - Source: add buildspec.yml for static website deployment
Status: All stages succeeded ✅
```

---

### Step 6: Website is Live!

**Your deployed website:**

```
URL: http://my-bucket-atul-123.s3-website.ap-southeast-2.amazonaws.com

Title: STATIC FIELD NOTES
Heading: FROM COMMIT TO WEBSITE.
Description: A small AWS demo, from a code change to a live static site.
```

**Visual representation of your website architecture:**

```mermaid
graph TB
    Browser["<span style='color: black;'>🌐 User Browser<br/>Visits Website</span>"]
    
    subgraph Website["<span style='color: black;'>Your Website Diagram (from screenshot)</span>"]
        Source["<span style='color: black;'>Git source<br/>Your index.html</span>"]
        CP["<span style='color: black;'>CodePipeline<br/>Moves the artifact</span>"]
        CB["<span style='color: black;'>CodeBuild<br/>Checks and packages it</span>"]
        S3["<span style='color: black;'>Amazon S3<br/>Stores the site files</span>"]
    end
    
    Browser --> S3
    Source --> CP
    CP --> CB
    CB --> S3
    
    style Browser fill:#1B3B6F,stroke:#fff,color:#fff
    style Website fill:#001f3f,stroke:#FFD700,stroke-width:3px
    style Source fill:#FFD700,stroke:#232F3E,color:#000
    style CP fill:#FFD700,stroke:#232F3E,color:#000
    style CB fill:#FFD700,stroke:#232F3E,color:#000
    style S3 fill:#FFD700,stroke:#232F3E,color:#000
```

---

## Understanding buildspec.yml

The **buildspec.yml** file is the instruction manual for CodeBuild.

### Basic Structure

```yaml
version: 0.2

phases:
  install:
    # Install dependencies
  pre_build:
    # Commands before build
  build:
    # Main build commands
  post_build:
    # Commands after build

artifacts:
  # Output files

cache:
  # Files to cache
```

### Example for Static Website

```yaml
version: 0.2

phases:
  build:
    commands:
      - echo "Building static website"
      - echo "No compilation needed for HTML/CSS/JS"
      - ls -la

artifacts:
  files:
    - '**/*'
  name: StaticWebsiteArtifact
```

**What this does:**

```mermaid
graph LR
    A["<span style='color: black;'>Phase: build<br/>Execute commands</span>"] --> B["<span style='color: black;'>echo messages<br/>List files</span>"]
    B --> C["<span style='color: black;'>artifacts section<br/>Collect all files</span>"]
    C --> D["<span style='color: black;'>Output artifact<br/>StaticWebsiteArtifact</span>"]
    
    style A fill:#FF9900,stroke:#232F3E,color:#000
    style B fill:#FFD700,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#44ff44,stroke:#232F3E,color:#000
```

### Example for React Application

```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      nodejs: 18
    commands:
      - echo "Installing dependencies"
      - npm install

  pre_build:
    commands:
      - echo "Running tests"
      - npm test

  build:
    commands:
      - echo "Building React application"
      - npm run build

  post_build:
    commands:
      - echo "Build completed"

artifacts:
  files:
    - '**/*'
  base-directory: 'build'
```

### buildspec.yml Phases Explained

```mermaid
graph TB
    Install["<span style='color: black;'>install<br/>Install dependencies<br/>npm install, pip install</span>"]
    PreBuild["<span style='color: black;'>pre_build<br/>Commands before build<br/>Run tests, linting</span>"]
    Build["<span style='color: black;'>build<br/>Main build process<br/>npm run build, mvn package</span>"]
    PostBuild["<span style='color: black;'>post_build<br/>Commands after build<br/>Package artifacts, sign files</span>"]
    
    Install --> PreBuild
    PreBuild --> Build
    Build --> PostBuild
    
    style Install fill:#FFD700,stroke:#232F3E,color:#000
    style PreBuild fill:#FFD700,stroke:#232F3E,color:#000
    style Build fill:#FF9900,stroke:#232F3E,color:#000
    style PostBuild fill:#FFD700,stroke:#232F3E,color:#000
```

### Artifacts Section

```yaml
artifacts:
  files:
    - '**/*'              # All files
    - 'dist/**/*'         # Only dist folder
    - 'build/index.html'  # Specific file
  
  base-directory: 'build'  # Root directory for artifacts
  
  name: MyBuildArtifact    # Artifact name
  
  discard-paths: yes       # Flatten directory structure
```

---

## Other AWS CI/CD Services

```mermaid
graph TB
    CICD["<span style='color: black;'>AWS CI/CD Services</span>"]
    
    CICD --> CC["<span style='color: black;'>CodeCommit<br/>Git Repository</span>"]
    CICD --> CB["<span style='color: black;'>CodeBuild<br/>Build & Test</span>"]
    CICD --> CP["<span style='color: black;'>CodePipeline<br/>Orchestration</span>"]
    CICD --> CD["<span style='color: black;'>CodeDeploy<br/>Deployment</span>"]
    CICD --> CA["<span style='color: black;'>CodeArtifact<br/>Package Management</span>"]
    
    style CICD fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style CC fill:#FFD700,stroke:#232F3E,color:#000
    style CB fill:#FFD700,stroke:#232F3E,color:#000
    style CP fill:#FFD700,stroke:#232F3E,color:#000
    style CD fill:#FFD700,stroke:#232F3E,color:#000
    style CA fill:#FFD700,stroke:#232F3E,color:#000
```

### 1. AWS CodeCommit

**Purpose:** Fully managed Git-based source control service.

**Alternative to:** GitHub, GitLab, Bitbucket

**Use when:** You want AWS-native Git hosting

```mermaid
graph LR
    Dev["<span style='color: black;'>Developer</span>"] -->|"git push"| CC["<span style='color: black;'>CodeCommit<br/>Repository</span>"]
    CC --> Pipeline["<span style='color: black;'>CodePipeline</span>"]
    
    style CC fill:#FF9900,stroke:#232F3E,color:#000
    style Dev fill:#1B3B6F,stroke:#fff,color:#fff
    style Pipeline fill:#FFD700,stroke:#232F3E,color:#000
```

### 2. AWS CodeDeploy

**Purpose:** Automates application deployments to various compute services.

**Targets:**
- EC2 instances
- AWS Lambda functions
- ECS services
- On-premises servers

```mermaid
graph TB
    CD["<span style='color: black;'>CodeDeploy</span>"]
    
    CD --> EC2["<span style='color: black;'>EC2 Instances<br/>Deploy to servers</span>"]
    CD --> Lambda["<span style='color: black;'>Lambda Functions<br/>Update function code</span>"]
    CD --> ECS["<span style='color: black;'>ECS Services<br/>Container deployments</span>"]
    CD --> OnPrem["<span style='color: black;'>On-Premises<br/>Your data center</span>"]
    
    style CD fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style EC2 fill:#FFD700,stroke:#232F3E,color:#000
    style Lambda fill:#FFD700,stroke:#232F3E,color:#000
    style ECS fill:#FFD700,stroke:#232F3E,color:#000
    style OnPrem fill:#FFD700,stroke:#232F3E,color:#000
```

**Deployment Strategies:**

```mermaid
graph TB
    Strategies["<span style='color: black;'>CodeDeploy Strategies</span>"]
    
    Strategies --> InPlace["<span style='color: black;'>In-Place<br/>Update existing instances</span>"]
    Strategies --> BlueGreen["<span style='color: black;'>Blue/Green<br/>New instances, then switch</span>"]
    Strategies --> Canary["<span style='color: black;'>Canary<br/>Gradual rollout</span>"]
    Strategies --> Linear["<span style='color: black;'>Linear<br/>Incremental updates</span>"]
    
    style Strategies fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#000
    style InPlace fill:#FFD700,stroke:#232F3E,color:#000
    style BlueGreen fill:#FFD700,stroke:#232F3E,color:#000
    style Canary fill:#FFD700,stroke:#232F3E,color:#000
    style Linear fill:#FFD700,stroke:#232F3E,color:#000
```

### 3. AWS CodeArtifact

**Purpose:** Secure package management for software development.

**Supports:** npm, Maven, Gradle, NuGet, PyPI, Twine

```mermaid
graph LR
    Dev["<span style='color: black;'>Developer</span>"] -->|"npm install"| CA["<span style='color: black;'>CodeArtifact<br/>Package Repository</span>"]
    CA -->|"Fetch packages"| NPM["<span style='color: black;'>npmjs.com</span>"]
    CA -->|"Cache packages"| Cache["<span style='color: black;'>Internal Cache</span>"]
    
    style CA fill:#FF9900,stroke:#232F3E,color:#000
    style Dev fill:#1B3B6F,stroke:#fff,color:#fff
```

---

## Complete CI/CD Workflow

### Full Production Pipeline

```mermaid
graph TB
    Dev["<span style='color: black;'>👨‍💻 Developers<br/>Write Code</span>"]
    
    subgraph Source["<span style='color: black;'>Source Control</span>"]
        GitHub["<span style='color: black;'>GitHub<br/>or CodeCommit</span>"]
    end
    
    subgraph Pipeline["<span style='color: black;'>AWS CodePipeline</span>"]
        S1["<span style='color: black;'>Source Stage<br/>Fetch Code</span>"]
        S2["<span style='color: black;'>Build Stage<br/>CodeBuild</span>"]
        S3["<span style='color: black;'>Test Stage<br/>Run Tests</span>"]
        S4["<span style='color: black;'>Staging Deploy<br/>Deploy to staging</span>"]
        S5["<span style='color: black;'>Manual Approval<br/>Review changes</span>"]
        S6["<span style='color: black;'>Production Deploy<br/>Deploy to prod</span>"]
    end
    
    subgraph Targets["<span style='color: black;'>Deployment Targets</span>"]
        Staging["<span style='color: black;'>Staging<br/>S3 or EC2</span>"]
        Production["<span style='color: black;'>Production<br/>S3 or EC2</span>"]
    end
    
    Dev -->|"git push"| GitHub
    GitHub --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> Staging
    Staging --> S5
    S5 -->|"Approved"| S6
    S6 --> Production
    
    style Dev fill:#1B3B6F,stroke:#fff,color:#fff
    style Source fill:#232F3E,stroke:#FFD700,stroke-width:2px
    style Pipeline fill:#FF9900,stroke:#232F3E,stroke-width:2px
    style Targets fill:#44ff44,stroke:#232F3E,stroke-width:2px
    style S1 fill:#FFD700,stroke:#232F3E,color:#000
    style S2 fill:#FFD700,stroke:#232F3E,color:#000
    style S3 fill:#FFD700,stroke:#232F3E,color:#000
    style S4 fill:#FFD700,stroke:#232F3E,color:#000
    style S5 fill:#ffa500,stroke:#232F3E,color:#000
    style S6 fill:#FFD700,stroke:#232F3E,color:#000
```

### What Happens When You Update Code

**Scenario:** You change the heading in index.html

```mermaid
sequenceDiagram
    participant Dev as You
    participant Git as GitHub
    participant Pipeline as CodePipeline
    participant Build as CodeBuild
    participant S3 as S3 Bucket
    participant User as Website Visitor
    
    Dev->>Dev: Edit index.html Change heading
    Dev->>Git: git commit and push
    
    Note over Git,Pipeline: DetectChanges true
    
    Git->>Pipeline: Webhook New commit
    Pipeline->>Git: Fetch latest code
    
    Note over Pipeline: Source stage complete
    
    Pipeline->>Build: Start build
    Build->>Build: Read buildspec.yml Package files
    Build->>Pipeline: Build artifacts ready
    
    Note over Pipeline: Build stage complete
    
    Pipeline->>S3: Deploy artifacts Extract files
    S3->>S3: Replace old files with new files
    
    Note over Pipeline: Deploy stage complete
    
    User->>S3: Visit website
    S3->>User: Serve updated HTML
    User->>User: See new heading
```

**Timeline:**
1. **0:00** - You push code to GitHub
2. **0:05** - Pipeline detects change and starts
3. **0:10** - Source stage fetches code
4. **0:15** - Build stage executes
5. **0:20** - Deploy stage uploads to S3
6. **0:25** - Website updated! ✅

**Total time:** ~25-30 seconds (for simple static site)

---

## Best Practices

### 1. Pipeline Organization

```mermaid
graph TB
    Env["<span style='color: black;'>Environment Strategy</span>"]
    
    Env --> Dev["<span style='color: black;'>Development Pipeline<br/>- Fast feedback<br/>- Skip manual approvals<br/>- Deploy to dev environment</span>"]
    
    Env --> Staging["<span style='color: black;'>Staging Pipeline<br/>- Full tests<br/>- Performance tests<br/>- Deploy to staging</span>"]
    
    Env --> Prod["<span style='color: black;'>Production Pipeline<br/>- Manual approval<br/>- Automated tests<br/>- Blue/green deployment<br/>- Rollback capability</span>"]
    
    style Env fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#000
    style Dev fill:#FFD700,stroke:#232F3E,color:#000
    style Staging fill:#FFD700,stroke:#232F3E,color:#000
    style Prod fill:#44ff44,stroke:#232F3E,color:#000
```

### 2. Build Optimization

**Caching Dependencies:**

```yaml
version: 0.2

phases:
  install:
    commands:
      - npm install

cache:
  paths:
    - 'node_modules/**/*'  # Cache node_modules
```

**Benefits:**
- Faster builds
- Reduced network usage
- Lower costs

### 3. Security Best Practices

```mermaid
graph TB
    Security["<span style='color: black;'>🔒 Security Checklist</span>"]
    
    Security --> IAM["<span style='color: black;'>IAM Roles<br/>Least privilege principle</span>"]
    Security --> Secrets["<span style='color: black;'>Secrets Management<br/>Use AWS Secrets Manager</span>"]
    Security --> Encryption["<span style='color: black;'>Encryption<br/>Encrypt artifacts at rest</span>"]
    Security --> VPC["<span style='color: black;'>VPC Configuration<br/>Run builds in private subnet</span>"]
    Security --> Scanning["<span style='color: black;'>Vulnerability Scanning<br/>Scan dependencies</span>"]
    
    style Security fill:#ff4444,stroke:#fff,stroke-width:3px,color:#fff
    style IAM fill:#FFD700,stroke:#232F3E,color:#000
    style Secrets fill:#FFD700,stroke:#232F3E,color:#000
    style Encryption fill:#FFD700,stroke:#232F3E,color:#000
    style VPC fill:#FFD700,stroke:#232F3E,color:#000
    style Scanning fill:#FFD700,stroke:#232F3E,color:#000
```

**Never hardcode secrets in buildspec.yml!**

```yaml
# ❌ Bad - Hardcoded secret
version: 0.2
phases:
  build:
    commands:
      - export API_KEY="abc123secret"

# ✅ Good - Use Parameter Store or Secrets Manager
version: 0.2
env:
  parameter-store:
    API_KEY: /myapp/api_key

phases:
  build:
    commands:
      - echo "API_KEY is securely loaded"
```

### 4. Cost Optimization

**CodeBuild Pricing:**
```
Build time: Pay per minute
Example: $0.005 per build minute (general1.small)
```

**Optimization tips:**

```mermaid
graph LR
    A["<span style='color: black;'>Cache dependencies<br/>Reduce install time</span>"] --> B["<span style='color: black;'>Use smaller<br/>compute types</span>"]
    B --> C["<span style='color: black;'>Delete old<br/>pipeline artifacts</span>"]
    C --> D["<span style='color: black;'>Use lifecycle<br/>policies on S3</span>"]
    
    style A fill:#FFD700,stroke:#232F3E,color:#000
    style B fill:#FFD700,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#44ff44,stroke:#232F3E,color:#000
```

### 5. Monitoring and Notifications

**Set up SNS notifications:**

```mermaid
graph LR
    Pipeline["<span style='color: black;'>CodePipeline</span>"] -->|"Success"| SNS["<span style='color: black;'>SNS Topic</span>"]
    Pipeline -->|"Failure"| SNS
    
    SNS --> Email["<span style='color: black;'>📧 Email</span>"]
    SNS --> Slack["<span style='color: black;'>💬 Slack</span>"]
    SNS --> Lambda["<span style='color: black;'>⚡ Lambda<br/>Custom actions</span>"]
    
    style Pipeline fill:#FF9900,stroke:#232F3E,color:#000
    style SNS fill:#FFD700,stroke:#232F3E,color:#000
```

---

## Troubleshooting

### Issue 1: Pipeline Not Triggering

**Symptoms:**
- Push code to GitHub
- Pipeline doesn't start

**Troubleshooting:**

```mermaid
graph TB
    Problem["<span style='color: black;'>Pipeline not triggering</span>"]
    
    Problem --> Q1{"<span style='color: black;'>DetectChanges<br/>enabled?</span>"}
    Q1 -->|No| Fix1["<span style='color: black;'>✅ Enable in<br/>source stage settings</span>"]
    Q1 -->|Yes| Q2{"<span style='color: black;'>Correct branch<br/>configured?</span>"}
    
    Q2 -->|No| Fix2["<span style='color: black;'>✅ Check branch name<br/>in source settings</span>"]
    Q2 -->|Yes| Q3{"<span style='color: black;'>GitHub connection<br/>valid?</span>"}
    
    Q3 -->|No| Fix3["<span style='color: black;'>✅ Reconnect GitHub<br/>in CodeConnections</span>"]
    Q3 -->|Yes| Fix4["<span style='color: black;'>✅ Check CloudWatch Events<br/>for webhook errors</span>"]
    
    style Problem fill:#ff4444,stroke:#fff,color:#fff
    style Q1 fill:#FFD700,stroke:#232F3E,color:#000
    style Q2 fill:#FFD700,stroke:#232F3E,color:#000
    style Q3 fill:#FFD700,stroke:#232F3E,color:#000
    style Fix1 fill:#44ff44,stroke:#232F3E,color:#000
    style Fix2 fill:#44ff44,stroke:#232F3E,color:#000
    style Fix3 fill:#44ff44,stroke:#232F3E,color:#000
    style Fix4 fill:#44ff44,stroke:#232F3E,color:#000
```

---

### Issue 2: Build Failing

**Check CodeBuild logs:**

```bash
# Navigate to CodeBuild → Build history → Select failed build
# Check "Build logs" section
```

**Common errors:**

| Error | Cause | Solution |
|-------|-------|----------|
| `YAML_FILE_ERROR` | Invalid buildspec.yml syntax | Validate YAML syntax |
| `CLIENT_ERROR` | Missing permissions | Check IAM role permissions |
| `BUILD_CONTAINER_UNABLE_TO_PULL_IMAGE` | Invalid Docker image | Use correct image name |
| `COMMAND_EXECUTION_ERROR` | Build command failed | Check command in buildspec.yml |

---

### Issue 3: Deploy Stage Failing

**Common causes:**

```mermaid
graph TB
    Deploy["<span style='color: black;'>Deploy Stage Failing</span>"]
    
    Deploy --> S3Perm["<span style='color: black;'>S3 Permissions<br/>Pipeline lacks PutObject</span>"]
    Deploy --> Bucket["<span style='color: black;'>Bucket Doesn't Exist<br/>Wrong bucket name</span>"]
    Deploy --> Extract["<span style='color: black;'>Extract Setting<br/>Set to true for website</span>"]
    Deploy --> Artifact["<span style='color: black;'>No Build Artifacts<br/>Build stage didn't output</span>"]
    
    style Deploy fill:#ff4444,stroke:#fff,color:#fff
    style S3Perm fill:#ffa500,stroke:#232F3E,color:#000
    style Bucket fill:#ffa500,stroke:#232F3E,color:#000
    style Extract fill:#ffa500,stroke:#232F3E,color:#000
    style Artifact fill:#ffa500,stroke:#232F3E,color:#000
```

**Solution:** Check IAM policy for CodePipeline service role:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:PutObject",
    "s3:GetObject",
    "s3:GetObjectVersion"
  ],
  "Resource": "arn:aws:s3:::my-bucket-atul-123/*"
}
```

---

### Issue 4: Website Shows ZIP File Instead of HTML

**Symptom:** Visiting S3 endpoint downloads a ZIP file

**Cause:** `Extract: false` in deploy stage

**Solution:**

```mermaid
graph LR
    A["<span style='color: black;'>Pipeline Settings</span>"] --> B["<span style='color: black;'>Deploy Stage</span>"]
    B --> C["<span style='color: black;'>Set Extract: true</span>"]
    C --> D["<span style='color: black;'>Re-run pipeline</span>"]
    D --> E["<span style='color: black;'>✅ Website works!</span>"]
    
    style A fill:#FF9900,stroke:#232F3E,color:#000
    style B fill:#FFD700,stroke:#232F3E,color:#000
    style C fill:#FFD700,stroke:#232F3E,color:#000
    style D fill:#FFD700,stroke:#232F3E,color:#000
    style E fill:#44ff44,stroke:#232F3E,color:#000
```

---

## Interview Preparation

### Key Concepts to Remember

```mermaid
graph TB
    Interview["<span style='color: black;'>🎯 Interview Topics</span>"]
    
    Interview --> CI["<span style='color: black;'>CI/CD Concepts<br/>- Continuous Integration<br/>- Continuous Delivery<br/>- Automation benefits</span>"]
    
    Interview --> Services["<span style='color: black;'>AWS Services<br/>- CodePipeline: Orchestrator<br/>- CodeBuild: Builder<br/>- CodeDeploy: Deployer</span>"]
    
    Interview --> Practical["<span style='color: black;'>Practical Implementation<br/>- GitHub integration<br/>- buildspec.yml<br/>- Artifact management</span>"]
    
    Interview --> Troubleshooting["<span style='color: black;'>Troubleshooting<br/>- Pipeline failures<br/>- Build errors<br/>- Deployment issues</span>"]
    
    style Interview fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style CI fill:#FFD700,stroke:#232F3E,color:#000
    style Services fill:#FFD700,stroke:#232F3E,color:#000
    style Practical fill:#FFD700,stroke:#232F3E,color:#000
    style Troubleshooting fill:#FFD700,stroke:#232F3E,color:#000
```

### Sample Interview Answer

**Q: Explain your CI/CD implementation.**

**Answer:**

> I implemented an automated CI/CD pipeline using AWS CodePipeline, CodeBuild, GitHub, and S3 to deploy a static website.
>
> **Architecture:**
> - **Source:** GitHub repository connected via AWS CodeConnections
> - **Build:** CodeBuild project executing buildspec.yml
> - **Deploy:** Automatic deployment to S3 website bucket
>
> **Workflow:**
> 1. Developer pushes code to GitHub main branch
> 2. CodePipeline automatically detects changes (DetectChanges: true)
> 3. Source stage fetches code and creates a ZIP artifact
> 4. Build stage invokes CodeBuild, which reads buildspec.yml and executes build commands
> 5. Deploy stage extracts artifacts and uploads to S3 bucket
> 6. Website is automatically updated
>
> **Key configurations:**
> - Pipeline execution mode: QUEUED to prevent race conditions
> - Artifact format: CODE_ZIP for transfer between stages
> - Deploy extract: true to unzip files in S3
> - Two separate S3 buckets: one for pipeline artifacts, one for website hosting
>
> **Benefits:**
> - Reduced manual deployment time from 10 minutes to 30 seconds
> - Eliminated human errors in deployment process
> - Enabled rapid iterations and testing
> - Automatic rollback capability on stage failures

---

## Summary

### Quick Reference

```mermaid
graph TB
    Summary["<span style='color: black;'>📚 Quick Reference</span>"]
    
    Summary --> What["<span style='color: black;'>What is what?<br/>CodePipeline = Manager<br/>CodeBuild = Builder<br/>buildspec.yml = Instructions</span>"]
    
    Summary --> Flow["<span style='color: black;'>Complete Flow<br/>Git Push → Detect → Source<br/>→ Build → Deploy → Live!</span>"]
    
    Summary --> Config["<span style='color: black;'>Key Configurations<br/>DetectChanges: true<br/>Extract: true<br/>Artifact management</span>"]
    
    Summary --> Remember["<span style='color: black;'>Remember<br/>2 S3 buckets (artifacts & website)<br/>GitHub connection required<br/>IAM permissions matter</span>"]
    
    style Summary fill:#FF9900,stroke:#232F3E,stroke-width:3px,color:#000
    style What fill:#FFD700,stroke:#232F3E,color:#000
    style Flow fill:#FFD700,stroke:#232F3E,color:#000
    style Config fill:#FFD700,stroke:#232F3E,color:#000
    style Remember fill:#FFD700,stroke:#232F3E,color:#000
```

### Service Comparison

| Service | Role | Key Feature |
|---------|------|-------------|
| **CodePipeline** | Orchestrator | Manages entire workflow |
| **CodeBuild** | Builder | Compiles and tests code |
| **CodeDeploy** | Deployer | Deploys to compute services |
| **CodeCommit** | Source Control | AWS-managed Git repository |
| **CodeArtifact** | Package Manager | Stores artifacts and packages |

### Next Steps

1. **Enhance your pipeline:**
   - Add test stage with actual tests
   - Add manual approval before production
   - Implement blue/green deployment

2. **Learn advanced topics:**
   - Cross-account deployments
   - Multi-region deployments
   - Canary deployments with CodeDeploy

3. **Practice exercises:**
   - Deploy a React application
   - Deploy a Node.js API to EC2
   - Deploy a Lambda function

---

## Additional Resources

### AWS Documentation
- [CodePipeline User Guide](https://docs.aws.amazon.com/codepipeline/)
- [CodeBuild User Guide](https://docs.aws.amazon.com/codebuild/)
- [buildspec.yml Reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)

### Pricing
- [CodePipeline Pricing](https://aws.amazon.com/codepipeline/pricing/)
  - $1.00 per active pipeline per month
- [CodeBuild Pricing](https://aws.amazon.com/codebuild/pricing/)
  - Pay per build minute
  - Example: $0.005/min (general1.small)

### Best Practice Guides
- [CI/CD Best Practices](https://aws.amazon.com/devops/continuous-integration/)
- [Security Best Practices for CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/security-best-practices.html)

---

**Last Updated:** 2024
**Version:** 1.0

**Project Completed:** ✅ Static Website CI/CD Pipeline
**Services Used:** AWS CodePipeline, AWS CodeBuild, GitHub, Amazon S3
**Website:** http://my-bucket-atul-123.s3-website.ap-southeast-2.amazonaws.com
