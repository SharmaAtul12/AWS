# Auto Scaling Groups (ASG) with Load Balancers

## Overview

You've reached one of the most important concepts in AWS: how **EC2**, **Launch Templates**, **Auto Scaling Groups**, **Target Groups**, and **Load Balancers** work together to create a scalable and highly available application.

This guide explains the complete architecture, why we configure each component, what happens behind the scenes, and what your current configuration actually does.

---

## 1. Understanding the Complete Architecture

You have built a system with three major responsibilities:

1. **Application Load Balancer**: Distributes incoming user requests
2. **Auto Scaling Group**: Manages the number of EC2 instances
3. **Launch Template**: Defines how new EC2 instances should be created

```mermaid
graph TB
    subgraph "Three Core Components"
        LB[Load Balancer<br/>Decides WHERE traffic goes]
        ASG[Auto Scaling Group<br/>Decides HOW MANY servers run]
        LT[Launch Template<br/>Decides HOW servers are configured]
    end
    
    LB -.Works with.-> ASG
    ASG -.Uses.-> LT
    LB -.Routes to.-> ASG
    
    style LB fill:#ff9999,stroke:#333,stroke-width:2px,color:#000
    style ASG fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style LT fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
```

**Think of it this way:**
- **Load Balancer** decides where traffic should go
- **Auto Scaling Group** decides how many servers should run
- **Launch Template** decides how each new server should be configured

These three components work together to create a resilient, scalable system.

---

## 2. What is a Launch Template?

Before understanding Auto Scaling, you need to understand the Launch Template.

### The Problem

Suppose you manually create an EC2 instance with these configurations:
- Amazon Linux AMI
- Instance type: t2.micro
- Security Group
- SSH key pair
- EBS volume
- User Data script to install Nginx

Now imagine your application receives more traffic, and you need **four additional EC2 instances**.

Would you manually configure all four instances again? That would be repetitive and error-prone.

### The Solution: Launch Template

```mermaid
graph LR
    LT[Launch Template<br/>servers-lt]
    
    subgraph "Configuration Blueprint"
        AMI[AMI<br/>Operating System]
        IT[Instance Type<br/>t2.micro]
        KP[Key Pair<br/>SSH Access]
        SG[Security Group<br/>Network Rules]
        ST[Storage<br/>EBS Volume]
        UD[User Data<br/>Install Software]
    end
    
    LT --> AMI
    LT --> IT
    LT --> KP
    LT --> SG
    LT --> ST
    LT --> UD
    
    style LT fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
```

**A Launch Template is a reusable blueprint that tells AWS how to launch an EC2 instance.**

### Your Launch Template: `servers-lt`

| Configuration | Purpose |
|--------------|---------|
| AMI | Operating system |
| Instance type | CPU and RAM (e.g., t2.micro) |
| Key pair | SSH access |
| Security Group | Network access rules |
| Storage | EBS configuration |
| User Data | Automatic software installation (Nginx) |

**Important:** Whenever Auto Scaling needs to launch another EC2 instance, it uses this template to create an instance with the exact same configuration.

---

## 3. What is an Auto Scaling Group?

An **Auto Scaling Group (ASG)** is a logical collection of EC2 instances that AWS manages together.

Instead of manually managing individual EC2 instances, you define rules for the entire group.

### Your Configuration

```mermaid
graph LR
    subgraph "Auto Scaling Group: servers-asg"
        MIN[Minimum: 1<br/>Never go below]
        DES[Desired: 2<br/>Target count]
        MAX[Maximum: 4<br/>Never exceed]
    end
    
    MIN -.-> DES
    DES -.-> MAX
    
    style MIN fill:#ffcccc,stroke:#333,stroke-width:2px,color:#000
    style DES fill:#ccffcc,stroke:#333,stroke-width:2px,color:#000
    style MAX fill:#ffcccc,stroke:#333,stroke-width:2px,color:#000
```

For example:
- **Minimum instances**: 1
- **Desired instances**: 2
- **Maximum instances**: 4

### A. Minimum Capacity = 1

This means AWS should maintain **at least one EC2 instance** in your Auto Scaling Group.

Even if application traffic becomes very low, the group shouldn't scale below one instance.

### B. Desired Capacity = 2

This is the number of instances you want running initially.

When you create your Auto Scaling Group, AWS launches enough instances to reach this desired capacity.

**So, AWS initially launches two EC2 instances.**

### C. Maximum Capacity = 4

This is the upper limit.

Even when application traffic increases, your Auto Scaling Group cannot scale beyond four instances.

### Visual Representation of Your Initial State

```mermaid
graph TB
    subgraph "Auto Scaling Group: servers-asg"
        subgraph "Active Instances"
            EC2_1[EC2 Instance 1<br/>✓ Running]
            EC2_2[EC2 Instance 2<br/>✓ Running]
        end
        subgraph "Available Capacity"
            EC2_3[EC2 Instance 3<br/>⏸ Not launched]
            EC2_4[EC2 Instance 4<br/>⏸ Not launched]
        end
    end
    
    MIN[Min: 1] -.-> EC2_1
    DES[Desired: 2] -.-> EC2_2
    MAX[Max: 4] -.-> EC2_4
    
    style EC2_1 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_2 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_3 fill:#D3D3D3,stroke:#333,stroke-width:2px,color:#000
    style EC2_4 fill:#D3D3D3,stroke:#333,stroke-width:2px,color:#000
```

**Initial configuration:**
- ✓ EC2 Instance 1: Running
- ✓ EC2 Instance 2: Running
- ⏸ EC2 Instance 3: Not launched (available capacity)
- ⏸ EC2 Instance 4: Not launched (available capacity)

---

## 4. Integrating Load Balancer with Auto Scaling

This is **the most important part** of your practical.

Before creating the Auto Scaling Group, you already had:
- **Application Load Balancer**: `servers-lb`
- **Target Group**: `webservers-tg`
- **Two EC2 instances** running Nginx

### The Integration Step

When creating the Auto Scaling Group, you selected:

> **Integrate with other services** → **Load balancing** → **Attach to an existing load balancer** → **Existing Target Group** → `webservers-tg`

```mermaid
graph TB
    ASG[Auto Scaling Group<br/>servers-asg]
    TG[Target Group<br/>webservers-tg]
    ALB[Load Balancer<br/>servers-lb]
    
    subgraph "EC2 Instances"
        EC2_1[EC2-1<br/>Nginx]
        EC2_2[EC2-2<br/>Nginx]
    end
    
    ASG -->|Auto-registers| TG
    TG -->|Health checks| EC2_1
    TG -->|Health checks| EC2_2
    ALB -->|Routes traffic| TG
    
    style ASG fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style TG fill:#ffcc99,stroke:#333,stroke-width:2px,color:#000
    style ALB fill:#ff9999,stroke:#333,stroke-width:2px,color:#000
    style EC2_1 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_2 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
```

### Why Did We Do This?

Because we want **Auto Scaling and Load Balancing to work together**.

Here's what happens automatically:

1. **Auto Scaling launches** a new EC2 instance using your Launch Template
2. **AWS automatically registers** that instance with `webservers-tg`
3. **The Target Group performs** health checks on the new instance
4. **Once the instance passes** its initial health check, the Load Balancer can send traffic to it

**You don't need to manually register every newly launched instance.**

Similarly, when Auto Scaling terminates an instance, it automatically deregisters it from the Target Group.

---

## 5. Complete Request Flow

Let's understand what happens when a user accesses your website.

```mermaid
graph TB
    Users[👥 End Users<br/>Accessing website]
    
    ALB[⚖️ Application Load Balancer<br/>servers-lb<br/>Receives HTTP/HTTPS requests]
    
    TG[🎯 Target Group<br/>webservers-tg<br/>Maintains healthy targets]
    
    subgraph ASG["🔄 Auto Scaling Group: servers-asg"]
        EC2_1[EC2 Instance 1<br/>✓ Healthy<br/>Nginx + Website]
        EC2_2[EC2 Instance 2<br/>✓ Healthy<br/>Nginx + Website]
    end
    
    Users -->|HTTP Request| ALB
    ALB -->|Routes to| TG
    TG -->|Forwards to| EC2_1
    TG -->|Forwards to| EC2_2
    
    style Users fill:#E6E6FA,stroke:#333,stroke-width:2px,color:#000
    style ALB fill:#ff9999,stroke:#333,stroke-width:2px,color:#000
    style TG fill:#ffcc99,stroke:#333,stroke-width:2px,color:#000
    style EC2_1 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_2 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style ASG fill:#E0F2F7,stroke:#333,stroke-width:2px,color:#000
```

### Example Traffic Distribution

- **User 1** sends a request → ALB forwards it to **EC2 Instance 1**
- **User 2** sends a request → ALB forwards it to **EC2 Instance 2**
- **User 3** sends a request → ALB forwards it to **EC2 Instance 1**
- **User 4** sends a request → ALB forwards it to **EC2 Instance 2**

The Load Balancer distributes traffic across available healthy targets according to its routing algorithm.

The Auto Scaling Group independently monitors and manages the EC2 fleet.

---

## 6. What Happens When Traffic Increases?

Now imagine your website becomes popular. Your two EC2 instances are receiving too many requests.

You want AWS to **automatically launch additional instances**.

This is where **Automatic Scaling** comes in.

### Your Current Configuration

| Setting | Your Configuration |
|---------|-------------------|
| Desired capacity | 2 |
| Minimum capacity | 1 |
| Maximum capacity | 4 |
| Target tracking policy | None |

**Important:** You have configured the scaling limits, but you haven't configured an automatic scaling policy.

This means:
- ✓ AWS starts with two instances
- ✓ You can manually increase desired capacity to three or four
- ✓ AWS can launch or terminate instances to maintain the updated desired capacity
- ✗ **But AWS will NOT automatically increase capacity just because CPU utilization or traffic increases**

### Enabling Automatic Scaling with a Scaling Policy

To enable demand-based automatic scaling, you need a **scaling policy**.

For example, you could configure a **Target Tracking Scaling Policy** with average CPU utilization set to 50%.

```mermaid
graph TB
    subgraph "Scenario 1: Low Traffic"
        CPU1[Average CPU: 25%<br/>Below 50% target]
        Action1[No action needed<br/>Keep 2 instances]
        CPU1 --> Action1
    end
    
    subgraph "Scenario 2: High Traffic"
        CPU2[Average CPU: 80%<br/>Above 50% target]
        Action2[Scale out!<br/>Launch instance 3]
        CPU2 --> Action2
    end
    
    subgraph "Scenario 3: Very High Traffic"
        CPU3[Average CPU: 85%<br/>Still above target]
        Action3[Scale out more!<br/>Launch instance 4<br/>Max reached]
        CPU3 --> Action3
    end
    
    style CPU1 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style Action1 fill:#E0F2F7,stroke:#333,stroke-width:2px,color:#000
    style CPU2 fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style Action2 fill:#FFA500,stroke:#333,stroke-width:2px,color:#000
    style CPU3 fill:#FF6347,stroke:#333,stroke-width:2px,color:#000
    style Action3 fill:#FF4500,stroke:#333,stroke-width:2px,color:#000
```

### Scaling Behavior Example

```mermaid
sequenceDiagram
    participant Traffic
    participant ASG as Auto Scaling Group
    participant CloudWatch
    participant EC2
    
    Note over Traffic,EC2: Normal Load (CPU: 30%)
    Traffic->>ASG: Moderate requests
    ASG->>EC2: 2 instances running
    
    Note over Traffic,EC2: Traffic Spike! (CPU: 80%)
    Traffic->>ASG: Heavy requests
    ASG->>CloudWatch: Check metrics
    CloudWatch-->>ASG: CPU > 50% target
    ASG->>EC2: Launch instance 3
    EC2-->>ASG: Instance 3 ready
    
    Note over Traffic,EC2: Traffic continues (CPU: 75%)
    ASG->>CloudWatch: Check metrics again
    CloudWatch-->>ASG: Still > 50%
    ASG->>EC2: Launch instance 4 (MAX)
    EC2-->>ASG: Instance 4 ready
    
    Note over Traffic,EC2: Traffic decreases (CPU: 25%)
    Traffic->>ASG: Lower requests
    ASG->>CloudWatch: Check metrics
    CloudWatch-->>ASG: CPU < 50% target
    ASG->>EC2: Terminate instance 4
    ASG->>EC2: Terminate instance 3
    Note over ASG,EC2: Back to 2 instances
```

AWS can then:
- **Increase** your instances from 2 → 3 → 4 (depending on demand)
- **Decrease** instances when demand drops, but **never below your minimum of 1**

---

## 7. What Happens If an EC2 Instance Crashes?

This is another important benefit of Auto Scaling: **Self-healing**.

```mermaid
graph TB
    subgraph "Initial State"
        EC2_1a[EC2 Instance 1<br/>✓ Running]
        EC2_2a[EC2 Instance 2<br/>✓ Running]
    end
    
    subgraph "Instance Failure"
        EC2_1b[EC2 Instance 1<br/>✓ Running]
        EC2_2b[EC2 Instance 2<br/>❌ Crashed]
    end
    
    subgraph "Auto Scaling Response"
        Detection[ASG detects<br/>unhealthy instance]
        Terminate[Terminate<br/>crashed instance]
        Launch[Launch replacement<br/>using Launch Template]
        Register[Register with<br/>Target Group]
    end
    
    subgraph "Final State"
        EC2_1c[EC2 Instance 1<br/>✓ Running]
        EC2_3c[EC2 Instance 3<br/>✓ Running - NEW]
    end
    
    EC2_2a -.Crash.-> EC2_2b
    EC2_2b --> Detection
    Detection --> Terminate
    Terminate --> Launch
    Launch --> Register
    Register --> EC2_3c
    
    style EC2_2a fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_2b fill:#FF6347,stroke:#333,stroke-width:2px,color:#000
    style Detection fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style Terminate fill:#FFA500,stroke:#333,stroke-width:2px,color:#000
    style Launch fill:#87CEEB,stroke:#333,stroke-width:2px,color:#000
    style Register fill:#98FB98,stroke:#333,stroke-width:2px,color:#000
    style EC2_3c fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
```

### Auto-Healing Process

Your Auto Scaling Group is responsible for maintaining its desired capacity.

If it detects that Instance 2 is unhealthy, it will:

1. **Mark the instance unhealthy**
2. **Terminate the unhealthy instance**
3. **Launch a replacement** using the Launch Template
4. **Register the replacement** with the Target Group
5. **Make it available** after it passes the Target Group's initial health check

### Health Check Configuration

Your configuration shows:
- **Health check type**: EC2
- **Health check grace period**: 300 seconds

**EC2 health checks** detect instance-level problems (e.g., instance stopped, hardware failure).

They don't necessarily detect whether your Nginx application is responding correctly.

**You can enable ELB (Elastic Load Balancing) health checks** for the Auto Scaling Group as well. Then, Auto Scaling can use the Target Group's health results to identify and replace instances whose application-level health checks fail.

The **300-second grace period** gives a newly launched instance time to initialize before Auto Scaling starts evaluating its health for replacement purposes.

---

## 8. Instance Maintenance Policy

An **Instance Maintenance Policy** controls how Auto Scaling handles instance replacements and refreshes while maintaining availability.

For example, suppose you want to update your application across all EC2 instances. You don't want all your existing servers to be terminated simultaneously.

```mermaid
graph LR
    subgraph "Without Maintenance Policy"
        A1[All 4 instances<br/>terminated at once]
        A2[Service downtime!<br/>❌]
        A1 --> A2
    end
    
    subgraph "With Maintenance Policy"
        B1[Terminate 1 instance]
        B2[Launch replacement]
        B3[Wait for healthy]
        B4[Repeat for next]
        B1 --> B2 --> B3 --> B4
    end
    
    style A2 fill:#FF6347,stroke:#333,stroke-width:2px,color:#000
    style B3 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
```

### Your Configuration

**Your configuration says: No policy**

That means you haven't configured a custom instance maintenance policy. This does **not** disable:
- Normal Auto Scaling
- Health-based replacement
- Scaling policies

It just means you haven't defined a specific controlled rollout strategy for instance refreshes.

---

## 9. Your Complete AWS Setup — Summarized

```mermaid
graph TB
    subgraph "User Traffic"
        Users[👥 Users]
    end
    
    subgraph "Load Balancing Layer"
        ALB[Application Load Balancer<br/>servers-lb]
        TG[Target Group<br/>webservers-tg]
    end
    
    subgraph "Auto Scaling Configuration"
        LT[Launch Template<br/>servers-lt<br/>Defines: AMI, Type, SG, User Data]
        ASG[Auto Scaling Group<br/>servers-asg<br/>Min: 1 | Desired: 2 | Max: 4]
    end
    
    subgraph "EC2 Instances"
        EC2_1[EC2-1<br/>Nginx]
        EC2_2[EC2-2<br/>Nginx]
        EC2_3[EC2-3<br/>On demand]
        EC2_4[EC2-4<br/>On demand]
    end
    
    Users -->|HTTP| ALB
    ALB --> TG
    TG --> EC2_1
    TG --> EC2_2
    TG -.-> EC2_3
    TG -.-> EC2_4
    
    ASG -->|Uses template| LT
    ASG -->|Manages| EC2_1
    ASG -->|Manages| EC2_2
    ASG -.->|Can launch| EC2_3
    ASG -.->|Can launch| EC2_4
    
    ASG -->|Auto-registers| TG
    
    style Users fill:#E6E6FA,stroke:#333,stroke-width:2px,color:#000
    style ALB fill:#ff9999,stroke:#333,stroke-width:2px,color:#000
    style TG fill:#ffcc99,stroke:#333,stroke-width:2px,color:#000
    style LT fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style ASG fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style EC2_1 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_2 fill:#90EE90,stroke:#333,stroke-width:2px,color:#000
    style EC2_3 fill:#D3D3D3,stroke:#333,stroke-width:2px,color:#000
    style EC2_4 fill:#D3D3D3,stroke:#333,stroke-width:2px,color:#000
```

### Configuration Summary Table

| Component | Your Resource | Responsibility |
|-----------|--------------|----------------|
| **Launch Template** | `servers-lt` | Defines EC2 configuration |
| **Auto Scaling Group** | `servers-asg` | Manages EC2 instances |
| **Load Balancer** | `servers-lb` | Distributes incoming traffic |
| **Target Group** | `webservers-tg` | Contains registered EC2 targets |
| **Minimum capacity** | 1 | Minimum number of instances |
| **Desired capacity** | 2 | Initial target number of instances |
| **Maximum capacity** | 4 | Maximum number of instances |
| **Health check grace period** | 300 seconds | Initialization grace period |
| **Scaling policy** | None | No demand-based automatic scaling configured |
| **Instance maintenance policy** | None | No custom maintenance policy |

---

## 10. Important Verification Steps

Before creating the Auto Scaling Group, you already had two manually created EC2 instances registered in `webservers-tg`.

When you create an Auto Scaling Group with desired capacity 2, AWS launches **two new instances** of its own using the Launch Template.

**It does NOT automatically adopt your previously created standalone EC2 instances.**

### What You Should Check

```mermaid
graph TB
    Check{Verification Required}
    
    Check -->|Check 1| ASG_Check[Open servers-asg → Instances<br/>Which instances belong to ASG?]
    Check -->|Check 2| TG_Check[Open webservers-tg → Targets<br/>Are old manual instances still there?]
    
    ASG_Check --> Result1[Should see 2 ASG-managed instances]
    TG_Check --> Result2[Could have 4 targets total:<br/>2 manual + 2 ASG]
    
    Result2 --> Warning[⚠️ This can cause confusion!<br/>Consider deregistering manual instances]
    
    style Check fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style Warning fill:#FFA500,stroke:#333,stroke-width:2px,color:#000
```

### Two Places to Check

1. **Open `servers-asg` → Instances**
   - Check which two EC2 instances belong to the Auto Scaling Group

2. **Open `webservers-tg` → Targets**
   - Check whether your original manually created instances are still registered alongside the new Auto Scaling instances

**This matters because you could temporarily have four registered targets even though your ASG desired capacity is only two.**

### Launch Template User Data

Also, make sure the **Launch Template's User Data installs and starts Nginx**, so newly launched instances can serve your website.

Example User Data script:
```bash
#!/bin/bash
yum update -y
yum install nginx -y
systemctl start nginx
systemctl enable nginx
echo "<h1>Hello from $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
```

---

## Key Takeaways

✅ **Launch Template** = Blueprint for creating EC2 instances

✅ **Auto Scaling Group** = Manages how many instances run

✅ **Load Balancer** = Distributes traffic to healthy instances

✅ **Integration** = ASG automatically registers/deregisters instances with Target Group

✅ **Self-Healing** = ASG replaces unhealthy instances automatically

✅ **Scaling Limits** = Min (1), Desired (2), Max (4)

✅ **Scaling Policy** = Required for automatic demand-based scaling

✅ **Health Checks** = EC2-level (instance) or ELB-level (application)

---

## In One Line

**Users → Load Balancer → Target Group → Auto Scaling Group → EC2 Instances (managed by Launch Template)**
