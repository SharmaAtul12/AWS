# AWS VPC (Virtual Private Cloud) - Complete Guide

## Table of Contents
1. [What is VPC?](#what-is-vpc)
2. [IP Addressing: IPv4 vs IPv6](#ip-addressing-ipv4-vs-ipv6)
3. [CIDR Blocks and IP Calculation](#cidr-blocks-and-ip-calculation)
4. [VPC Components](#vpc-components)
5. [Security: Security Groups vs NACLs](#security-security-groups-vs-nacls)
6. [Practical: Building a VPC with Public and Private Subnets](#practical-building-a-vpc-with-public-and-private-subnets)
7. [VPC Peering](#vpc-peering)
8. [Key Concepts Summary](#key-concepts-summary)

---

## What is VPC?

**VPC (Virtual Private Cloud)** is your own logically isolated network inside AWS where you have complete control over:
- IP address ranges
- Subnets
- Route tables
- Network gateways
- Security settings

```mermaid
graph TB
    subgraph AWS["AWS Cloud"]
        subgraph VPC["VPC - Virtual Private Cloud"]
            subgraph PublicSubnet["Public Subnet"]
                EC2["EC2 Instance<br/>(Web Server)"]
            end
            subgraph PrivateSubnet["Private Subnet"]
                RDS["RDS Database"]
            end
            IGW["Internet Gateway"]
            NAT["NAT Gateway"]
        end
    end
    
    Internet["Internet"] <--> IGW
    IGW <--> EC2
    EC2 <--> RDS
    NAT <--> IGW
    RDS -.->|Outbound Only| NAT
    
    style VPC fill:#1a1a2e
    style PublicSubnet fill:#0f3460
    style PrivateSubnet fill:#16213e
    style IGW fill:#e94560
    style NAT fill:#e94560
```

### Key Points:
- **Public Subnet**: Contains resources that need direct internet access (e.g., web servers)
- **Private Subnet**: Contains resources that should not be directly accessible from the internet (e.g., databases)
- **Internet Gateway (IGW)**: Connects VPC to the internet
- **NAT Gateway**: Allows private subnet resources to access the internet outbound (but not inbound)

---

## IP Addressing: IPv4 vs IPv6

### IPv4 (Internet Protocol Version 4)

**Structure:**
- Uses **32 bits**
- Contains **4 sets** of numbers separated by dots (.)
- Each set ranges from **0 to 255**
- Uses **decimal notation**

**Example:**
```
192.168.1.10
```

**Total addresses:** ~4.3 billion

```mermaid
graph LR
    A["IPv4 Address"] --> B["192.168.1.10"]
    B --> C["32 bits"]
    B --> D["Decimal Format"]
    B --> E["4 octets"]
    B --> F["~4.3 Billion Addresses"]
```

### IPv6 (Internet Protocol Version 6)

**Structure:**
- Uses **128 bits**
- Contains **8 groups** of hexadecimal digits
- Groups are separated by colons (:)
- Uses **hexadecimal notation** (0–9, A–F)

**Example:**
```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

**Total addresses:** ~340 undecillion (340 × 10³⁶)

### IPv4 vs IPv6 Comparison

| Feature | IPv4 | IPv6 |
|---------|------|------|
| **Bits** | 32 bits | 128 bits |
| **Format** | Decimal | Hexadecimal |
| **Separator** | Dot (.) | Colon (:) |
| **Groups** | 4 | 8 |
| **Address Space** | ~4.3 billion | ~340 undecillion |
| **Example** | 192.168.1.10 | 2001:0db8:85a3::7334 |

### Why IPv6?
- IPv4 addresses were running out due to the explosive growth of internet-connected devices
- IPv6 provides a virtually unlimited address space
- Improved routing and better security features

**AWS VPC Support:**
- You can assign **IPv4 CIDR blocks**, **IPv6 CIDR blocks**, or **both** when creating a VPC
- IPv6 is optional but recommended for future-proofing

---

## CIDR Blocks and IP Calculation

### What is CIDR?

**CIDR (Classless Inter-Domain Routing)** defines the IP address range available in your VPC or subnet.

**Format:**
```
10.0.0.0/16
```

- `10.0.0.0` = Base IP address
- `/16` = Network prefix (number of fixed bits)

### IP Calculation Formula

```
Total IP Addresses = 2^(32 - CIDR prefix)
```

```mermaid
graph TD
    A["CIDR Block: 10.0.0.0/16"] --> B["32 - 16 = 16"]
    B --> C["2^16 = 65,536 IP addresses"]
    
    D["CIDR Block: 10.0.0.0/24"] --> E["32 - 24 = 8"]
    E --> F["2^8 = 256 IP addresses"]
    
    G["CIDR Block: 10.0.0.0/28"] --> H["32 - 28 = 4"]
    H --> I["2^4 = 16 IP addresses"]
```

### CIDR Examples

| CIDR Block | Calculation | Total IPs | AWS Reserved | Usable IPs |
|------------|-------------|-----------|--------------|------------|
| 10.0.0.0/16 | 2^16 | 65,536 | 5 | 65,531 |
| 172.31.0.0/20 | 2^12 | 4,096 | 5 | 4,091 |
| 10.0.0.0/24 | 2^8 | 256 | 5 | 251 |
| 10.0.0.0/28 | 2^4 | 16 | 5 | 11 |

### Quick Rule
> **Smaller CIDR prefix = More IP addresses**
> - /16 → Many IPs (65,536)
> - /24 → Moderate IPs (256)
> - /28 → Few IPs (16)

### AWS CIDR Limitations

**For VPC:**
- IPv4 CIDR prefix must be between **/16** and **/28**
- Example valid ranges: 10.0.0.0/16, 172.31.0.0/20, 192.168.0.0/24

**For Subnets:**
- Must be within the VPC CIDR range
- Must not overlap with other subnets
- Must be between /16 and /28

**AWS Reserved IPs:**

AWS reserves **5 IP addresses** in every subnet:

For subnet `10.0.0.0/24`:
- `10.0.0.0` → Network address
- `10.0.0.1` → VPC router
- `10.0.0.2` → DNS server
- `10.0.0.3` → Reserved for future use
- `10.0.0.255` → Network broadcast

**Usable IPs:** 256 - 5 = **251**

### Subnet CIDR Planning Example

```mermaid
graph TB
    VPC["VPC: 10.0.0.0/16<br/>Total: 65,536 IPs"]
    
    VPC --> Sub1["Public Subnet 1<br/>10.0.0.0/24<br/>256 IPs"]
    VPC --> Sub2["Private Subnet 1<br/>10.0.1.0/24<br/>256 IPs"]
    VPC --> Sub3["Public Subnet 2<br/>10.0.2.0/24<br/>256 IPs"]
    VPC --> Sub4["Private Subnet 2<br/>10.0.3.0/24<br/>256 IPs"]
    VPC --> Remaining["Remaining Space<br/>10.0.4.0 - 10.0.255.255<br/>65,024 IPs"]
    
    style VPC fill:#1a1a2e
    style Sub1 fill:#0f3460
    style Sub2 fill:#16213e
    style Sub3 fill:#0f3460
    style Sub4 fill:#16213e
```

**Important:** Subnet CIDRs must NOT overlap!

✅ **Valid:**
- Subnet A: 10.0.0.0/24 (10.0.0.0 - 10.0.0.255)
- Subnet B: 10.0.1.0/24 (10.0.1.0 - 10.0.1.255)

❌ **Invalid:**
- Subnet A: 10.0.0.0/24
- Subnet B: 10.0.0.128/25 (overlaps with Subnet A)

---

## VPC Components

### 1. Subnets

A **subnet** is a segment of a VPC's IP address range where you can place groups of resources.

**Types:**
- **Public Subnet**: Has a route to an Internet Gateway
- **Private Subnet**: Does not have a direct route to an Internet Gateway

```mermaid
graph LR
    VPC["VPC<br/>10.0.0.0/16"]
    
    VPC --> PubSub["Public Subnet<br/>10.0.0.0/24<br/>Route to IGW"]
    VPC --> PrivSub["Private Subnet<br/>10.0.1.0/24<br/>No direct internet route"]
    
    PubSub --> EC2_1["EC2 Instance<br/>10.0.0.10"]
    PubSub --> EC2_2["EC2 Instance<br/>10.0.0.11"]
    
    PrivSub --> RDS["RDS Database<br/>10.0.1.20"]
    PrivSub --> Cache["ElastiCache<br/>10.0.1.21"]
```

### 2. Internet Gateway (IGW)

An **Internet Gateway** allows communication between resources in your VPC and the internet.

**Key Points:**
- Must be attached to a VPC
- Provides a target for internet-routable traffic
- Performs NAT for instances with public IP addresses

```mermaid
sequenceDiagram
    participant User as User (Internet)
    participant IGW as Internet Gateway
    participant EC2 as EC2 (Public Subnet)
    
    User->>IGW: HTTP Request
    IGW->>EC2: Forward to EC2
    EC2->>IGW: HTTP Response
    IGW->>User: Return Response
```

### 3. NAT Gateway

A **NAT Gateway** enables instances in a private subnet to connect to the internet (for updates, patches, etc.) while preventing inbound connections from the internet.

**Important:**
- Must be placed in a **public subnet**
- Requires an **Elastic IP address**
- Private subnet must have a route to the NAT Gateway

```mermaid
sequenceDiagram
    participant EC2_Private as EC2 (Private Subnet)
    participant NAT as NAT Gateway
    participant IGW as Internet Gateway
    participant Internet as Internet
    
    EC2_Private->>NAT: Outbound request<br/>(e.g., software update)
    NAT->>IGW: Forward with NAT's public IP
    IGW->>Internet: Send request
    Internet->>IGW: Response
    IGW->>NAT: Return response
    NAT->>EC2_Private: Forward to private EC2
    
    Note over Internet,EC2_Private: Internet CANNOT initiate<br/>connection to private EC2
```

### 4. Route Tables

A **Route Table** contains rules (routes) that determine where network traffic is directed.

**Types:**
- **Public Route Table**: Routes internet traffic through IGW
- **Private Route Table**: Routes internet traffic through NAT Gateway (if needed)

```mermaid
graph TB
    subgraph "Public Route Table"
        PubRT["Destination | Target<br/>10.0.0.0/16 | local<br/>0.0.0.0/0 | Internet Gateway"]
    end
    
    subgraph "Private Route Table"
        PrivRT["Destination | Target<br/>10.0.0.0/16 | local<br/>0.0.0.0/0 | NAT Gateway"]
    end
    
    PubRT --> PubSub["Public Subnet"]
    PrivRT --> PrivSub["Private Subnet"]
```

**Route Explanation:**
- `10.0.0.0/16 → local`: Traffic within the VPC stays within the VPC
- `0.0.0.0/0 → IGW/NAT`: All other traffic goes to the internet via IGW or NAT

---

## Security: Security Groups vs NACLs

AWS provides two layers of security for your VPC:

```mermaid
graph TB
    Internet["Internet"]
    
    subgraph VPC["VPC"]
        subgraph Subnet["Subnet"]
            NACL["Network ACL<br/>(Subnet Level)"]
            
            subgraph Instance["EC2 Instance"]
                SG["Security Group<br/>(Instance Level)"]
                App["Application"]
            end
        end
    end
    
    Internet --> NACL
    NACL --> SG
    SG --> App
    
    style NACL fill:#e94560
    style SG fill:#0f3460
```

### Security Groups (SG)

**Definition:** Virtual firewall at the **resource/network interface level**.

**Characteristics:**
- **Stateful**: Return traffic is automatically allowed
- **Allow rules only**: Cannot create explicit DENY rules
- **Applied to**: EC2 instances, RDS, Load Balancers, etc.
- **Default**: All inbound traffic denied, all outbound traffic allowed

**Example Rules:**

| Type | Protocol | Port | Source | Purpose |
|------|----------|------|--------|---------|
| Inbound | TCP | 22 | 203.0.113.0/24 | SSH access |
| Inbound | TCP | 80 | 0.0.0.0/0 | HTTP traffic |
| Inbound | TCP | 443 | 0.0.0.0/0 | HTTPS traffic |
| Outbound | All | All | 0.0.0.0/0 | All outbound |

### Network ACLs (NACLs)

**Definition:** Firewall at the **subnet level**.

**Characteristics:**
- **Stateless**: Must explicitly allow both inbound and outbound traffic
- **Allow and DENY rules**: Can explicitly deny traffic
- **Applied to**: Entire subnets
- **Default**: Allows all inbound and outbound traffic
- **Rule evaluation**: In numerical order

**Example Rules:**

| Rule # | Type | Protocol | Port | Source/Dest | Allow/Deny |
|--------|------|----------|------|-------------|------------|
| 100 | Inbound | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | Inbound | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | Inbound | TCP | 22 | 203.0.113.0/24 | ALLOW |
| 130 | Inbound | TCP | 22 | 0.0.0.0/0 | DENY |
| * | Inbound | All | All | 0.0.0.0/0 | DENY |
| 100 | Outbound | TCP | 80 | 0.0.0.0/0 | ALLOW |
| * | Outbound | All | All | 0.0.0.0/0 | DENY |

### Security Groups vs NACLs Comparison

| Feature | Security Group | NACL |
|---------|----------------|------|
| **Level** | Instance/ENI | Subnet |
| **State** | Stateful | Stateless |
| **Rules** | Allow only | Allow and Deny |
| **Rule Processing** | All rules evaluated | Rules evaluated in order |
| **Applies to** | Instances explicitly associated | All instances in subnet |
| **Default** | Denies all inbound | Allows all traffic |

```mermaid
graph TB
    Request["Incoming Request"]
    
    Request --> NACL_Check{"NACL<br/>Allow?"}
    NACL_Check -->|No| Deny1["❌ Blocked at Subnet"]
    NACL_Check -->|Yes| SG_Check{"Security Group<br/>Allow?"}
    
    SG_Check -->|No| Deny2["❌ Blocked at Instance"]
    SG_Check -->|Yes| EC2["✅ Reaches EC2 Instance"]
    
    EC2 --> Response["Response Traffic"]
    Response -->|Stateful| SG_Auto["SG: Auto-allowed"]
    SG_Auto --> NACL_Out{"NACL Outbound<br/>Rule?"}
    NACL_Out -->|No| Deny3["❌ Response Blocked"]
    NACL_Out -->|Yes| Success["✅ Response Sent"]
    
    style Deny1 fill:#ff4444
    style Deny2 fill:#ff4444
    style Deny3 fill:#ff4444
    style Success fill:#44ff44
    style EC2 fill:#44ff44
```

### Key Concept: Stateful vs Stateless

**Stateful (Security Groups):**
```
Inbound: Allow TCP port 80 from 0.0.0.0/0
→ Return traffic automatically allowed (no outbound rule needed)
```

**Stateless (NACLs):**
```
Inbound: Allow TCP port 80 from 0.0.0.0/0
Outbound: Must also allow TCP ephemeral ports (1024-65535) to 0.0.0.0/0
→ Both directions must be explicitly configured
```

---

## Practical: Building a VPC with Public and Private Subnets

Let's build a complete VPC architecture with:
- Public subnet with an EC2 instance
- Private subnet with an EC2 instance
- Internet Gateway for public access
- NAT Gateway for private subnet internet access

### Architecture Overview

```mermaid
graph TB
    Internet["☁️ Internet"]
    
    subgraph AWS["AWS Cloud"]
        subgraph VPC["VPC: 10.0.0.0/16"]
            IGW["Internet Gateway"]
            
            subgraph PublicSubnet["Public Subnet: 10.0.0.0/24"]
                NAT["NAT Gateway<br/>(with Elastic IP)"]
                EC2_Public["EC2 Instance<br/>(Bastion Host)<br/>Public IP: 13.235.x.x<br/>Private IP: 10.0.0.10"]
            end
            
            subgraph PrivateSubnet["Private Subnet: 10.0.1.0/24"]
                EC2_Private["EC2 Instance<br/>(Database Server)<br/>Private IP: 10.0.1.20"]
            end
            
            PubRT["Public Route Table<br/>0.0.0.0/0 → IGW"]
            PrivRT["Private Route Table<br/>0.0.0.0/0 → NAT"]
        end
    end
    
    Internet <-->|"Direct Access"| IGW
    IGW <--> EC2_Public
    NAT <--> IGW
    EC2_Private -.->|"Outbound Only"| NAT
    EC2_Public <-->|"SSH via Private IP"| EC2_Private
    
    PubRT -.->|"Associated with"| PublicSubnet
    PrivRT -.->|"Associated with"| PrivateSubnet
    
    style VPC fill:#1a1a2e,stroke:#fff,stroke-width:3px
    style PublicSubnet fill:#0f3460,stroke:#4ecca3
    style PrivateSubnet fill:#16213e,stroke:#e94560
    style IGW fill:#4ecca3
    style NAT fill:#ffd700
```

### Step-by-Step Implementation

#### Step 1: Create a VPC

**Configuration:**
```
Name: my-first-vpc
IPv4 CIDR: 10.0.0.0/16
IPv6 CIDR: No IPv6
Tenancy: Default
```

**Result:** 65,536 IP addresses available

---

#### Step 2: Create Subnets

**A. Public Subnet**
```
Name: public-subnet
VPC: my-first-vpc
Availability Zone: ap-south-1a
IPv4 CIDR: 10.0.0.0/24
```
- Total IPs: 256
- AWS Reserved: 5
- Usable IPs: 251

**B. Private Subnet**
```
Name: private-subnet
VPC: my-first-vpc
Availability Zone: ap-south-1a
IPv4 CIDR: 10.0.1.0/24
```
- Total IPs: 256
- AWS Reserved: 5
- Usable IPs: 251

**Why 10.0.1.0/24?**
- Public subnet uses 10.0.0.0/24 (10.0.0.0 - 10.0.0.255)
- Private subnet uses 10.0.1.0/24 (10.0.1.0 - 10.0.1.255)
- Different third octet (0 vs 1) ensures no overlap

---

#### Step 3: Create Route Tables

**A. Public Route Table**
```
Name: public-route-table
VPC: my-first-vpc

Routes:
┌────────────────┬──────────────────────┐
│ Destination    │ Target               │
├────────────────┼──────────────────────┤
│ 10.0.0.0/16    │ local                │
│ 0.0.0.0/0      │ Internet Gateway     │
└────────────────┴──────────────────────┘

Subnet Associations:
- public-subnet
```

**B. Private Route Table**
```
Name: private-route-table
VPC: my-first-vpc

Routes (initially):
┌────────────────┬──────────────────────┐
│ Destination    │ Target               │
├────────────────┼──────────────────────┤
│ 10.0.0.0/16    │ local                │
└────────────────┴──────────────────────┘

Subnet Associations:
- private-subnet
```

**Route Meanings:**
- `10.0.0.0/16 → local`: Traffic within VPC stays in VPC
- `0.0.0.0/0 → IGW`: All other traffic goes to internet via IGW

---

#### Step 4: Create and Attach Internet Gateway

**Configuration:**
```
Name: my-first-internet-gateway
```

**Actions:**
1. Create the Internet Gateway
2. Select it and click "Attach to VPC"
3. Select `my-first-vpc`

**Update Public Route Table:**
- Add route: `0.0.0.0/0` → `my-first-internet-gateway`

---

#### Step 5: Launch Public EC2 Instance

**Configuration:**
```
Name: public-ec2
AMI: Amazon Linux 2
Instance Type: t2.micro
Network Settings:
  VPC: my-first-vpc
  Subnet: public-subnet
  Auto-assign Public IP: Enable
Security Group:
  Inbound Rules:
    - Type: SSH
      Port: 22
      Source: My IP (203.0.113.x/32)
Key Pair: my-keypair.pem
```

**Result:**
- Public IP: 13.235.x.x
- Private IP: 10.0.0.10

---

#### Step 6: Launch Private EC2 Instance

**Configuration:**
```
Name: private-ec2
AMI: Amazon Linux 2
Instance Type: t2.micro
Network Settings:
  VPC: my-first-vpc
  Subnet: private-subnet
  Auto-assign Public IP: Disable
Security Group:
  Inbound Rules:
    - Type: SSH
      Port: 22
      Source: Security Group of public-ec2
Key Pair: private-keypair.pem
```

**Result:**
- Public IP: None
- Private IP: 10.0.1.20

---

#### Step 7: Connect to Private EC2 via Public EC2 (Bastion Host)

```mermaid
sequenceDiagram
    participant You as Your Laptop
    participant Public as Public EC2<br/>13.235.x.x
    participant Private as Private EC2<br/>10.0.1.20
    
    You->>Public: SSH using public IP<br/>ssh -i public-key.pem ec2-user@13.235.x.x
    Note over You,Public: Connected to public EC2
    
    You->>Public: Upload private-keypair.pem<br/>(using SCP or SFTP)
    
    Public->>Private: SSH using private IP<br/>ssh -i private-keypair.pem ec2-user@10.0.1.20
    Note over Public,Private: Connected to private EC2
```

**Commands:**

**On your laptop:**
```bash
# Connect to public EC2
ssh -i public-key.pem ec2-user@13.235.x.x

# Or upload the private key (from another terminal)
scp -i public-key.pem private-keypair.pem ec2-user@13.235.x.x:~/
```

**On public EC2:**
```bash
# Set correct permissions
chmod 400 private-keypair.pem

# Connect to private EC2 using its private IP
ssh -i private-keypair.pem ec2-user@10.0.1.20
```

**Why use private IP?**
- Both EC2 instances are in the same VPC
- The `local` route (10.0.0.0/16) allows them to communicate privately

**Security Best Practice:**
> In production, avoid uploading private keys to bastion hosts. Instead, use:
> - AWS Systems Manager Session Manager
> - SSH agent forwarding
> - Temporary credentials

---

#### Step 8: Test Internet Connectivity from Private EC2

**On private EC2:**
```bash
# Try to ping Google
ping google.com
```

**Result:** ❌ **Fails**

**Why?**
- Private subnet route table has no route to the internet
- Only local route (10.0.0.0/16) exists

---

#### Step 9: Create NAT Gateway

**Configuration:**
```
Name: my-nat-gateway
Subnet: public-subnet (MUST be public!)
Elastic IP: Allocate new Elastic IP
```

**Why public subnet?**
- NAT Gateway needs access to the Internet Gateway
- Only public subnets have routes to IGW

```mermaid
graph LR
    Private["Private EC2"] -->|"1. Outbound request"| NAT["NAT Gateway<br/>(in public subnet)"]
    NAT -->|"2. Forward with<br/>NAT's public IP"| IGW["Internet Gateway"]
    IGW -->|"3. To internet"| Internet["Internet"]
    
    style Private fill:#16213e
    style NAT fill:#ffd700
    style IGW fill:#4ecca3
```

---

#### Step 10: Update Private Route Table

**Add route to NAT Gateway:**
```
Destination: 0.0.0.0/0
Target: my-nat-gateway
```

**Updated Private Route Table:**
```
┌────────────────┬──────────────────────┐
│ Destination    │ Target               │
├────────────────┼──────────────────────┤
│ 10.0.0.0/16    │ local                │
│ 0.0.0.0/0      │ NAT Gateway          │
└────────────────┴──────────────────────┘
```

---

#### Step 11: Test Again

**On private EC2:**
```bash
# Now this works!
ping google.com

# Install packages
sudo yum update -y
sudo yum install -y httpd
```

**Result:** ✅ **Success!**

The private EC2 can now:
- Download updates
- Install packages
- Access external APIs

But the internet still **cannot** initiate connections to it.

---

### Traffic Flow Visualization

**Scenario 1: User accesses Public EC2**

```mermaid
sequenceDiagram
    participant User as User (Internet)
    participant IGW as Internet Gateway
    participant PubEC2 as Public EC2
    participant PrivEC2 as Private EC2
    participant RDS as RDS Database
    
    User->>IGW: HTTP Request
    IGW->>PubEC2: Forward to 10.0.0.10
    PubEC2->>PrivEC2: Query via private IP
    PrivEC2->>RDS: Database query
    RDS->>PrivEC2: Return data
    PrivEC2->>PubEC2: Return data
    PubEC2->>IGW: HTTP Response
    IGW->>User: Return to user
```

**Scenario 2: Private EC2 downloads updates**

```mermaid
sequenceDiagram
    participant PrivEC2 as Private EC2<br/>10.0.1.20
    participant PrivRT as Private Route Table
    participant NAT as NAT Gateway
    participant IGW as Internet Gateway
    participant Repo as Package Repository
    
    PrivEC2->>PrivRT: Request: yum update
    PrivRT->>NAT: Route to NAT (0.0.0.0/0)
    NAT->>IGW: Translate source IP<br/>to NAT's Elastic IP
    IGW->>Repo: Fetch packages
    Repo->>IGW: Return packages
    IGW->>NAT: Forward response
    NAT->>PrivEC2: Deliver to 10.0.1.20
    
    Note over Repo,PrivEC2: Repo cannot initiate<br/>connection to private EC2
```

---

### Complete Configuration Summary

| Component | Configuration |
|-----------|---------------|
| **VPC** | 10.0.0.0/16 (65,536 IPs) |
| **Public Subnet** | 10.0.0.0/24 (256 IPs) |
| **Private Subnet** | 10.0.1.0/24 (256 IPs) |
| **Internet Gateway** | Attached to VPC |
| **NAT Gateway** | In public subnet with Elastic IP |
| **Public Route Table** | 0.0.0.0/0 → IGW |
| **Private Route Table** | 0.0.0.0/0 → NAT |
| **Public EC2** | 10.0.0.10 + public IP |
| **Private EC2** | 10.0.1.20 (no public IP) |

---

## VPC Peering

**VPC Peering** allows two VPCs to communicate privately using AWS's internal network, without going through the public internet.

### Use Cases
- Connect production and staging environments
- Share resources between different AWS accounts
- Connect VPCs in different regions

```mermaid
graph LR
    subgraph VPC1["telusko-vpc<br/>10.0.0.0/16"]
        EC2_1["Web Server<br/>10.0.1.10"]
    end
    
    subgraph VPC2["default-vpc<br/>172.31.0.0/16"]
        EC2_2["Database Server<br/>172.31.10.20"]
    end
    
    EC2_1 <-->|"VPC Peering<br/>Private Communication"| EC2_2
    
    style VPC1 fill:#0f3460
    style VPC2 fill:#16213e
```

### Key Requirements

1. **Non-overlapping CIDR blocks**
   - ✅ VPC A: 10.0.0.0/16, VPC B: 172.31.0.0/16
   - ❌ VPC A: 10.0.0.0/16, VPC B: 10.0.0.0/16

2. **Route tables must be updated on BOTH sides**

3. **Security Groups must allow traffic**

4. **Peering is NOT transitive**

```mermaid
graph LR
    A["VPC A"] <-->|"Peering 1"| B["VPC B"]
    B <-->|"Peering 2"| C["VPC C"]
    
    A -.->|"❌ No automatic<br/>connection"| C
    
    style A fill:#0f3460
    style B fill:#16213e
    style C fill:#0f3460
```

If VPC A peers with B, and B peers with C, A cannot automatically communicate with C. You need a separate peering connection between A and C.

### Step-by-Step: Setting Up VPC Peering

#### Step 1: Create Peering Connection

**Configuration:**
```
Name: telusko-connection
Requester VPC: telusko-vpc (10.0.0.0/16)
Accepter VPC: default-vpc (172.31.0.0/16)
Account: My account
Region: Same region (ap-south-1)
```

**Action:** Create peering connection

**Status:** Pending Acceptance

---

#### Step 2: Accept Peering Request

**Action:**
1. Go to Peering Connections
2. Select `telusko-connection`
3. Actions → Accept Request

**Status:** Active

---

#### Step 3: Update Route Tables

**A. telusko-vpc Route Table**

Add route to default-vpc:
```
Destination: 172.31.0.0/16
Target: telusko-connection (peering connection)
```

**Complete routes:**
```
┌────────────────┬──────────────────────────┐
│ Destination    │ Target                   │
├────────────────┼──────────────────────────┤
│ 10.0.0.0/16    │ local                    │
│ 172.31.0.0/16  │ VPC Peering Connection   │
└────────────────┴──────────────────────────┘
```

**B. default-vpc Route Table**

Add route to telusko-vpc:
```
Destination: 10.0.0.0/16
Target: telusko-connection (peering connection)
```

**Complete routes:**
```
┌────────────────┬──────────────────────────┐
│ Destination    │ Target                   │
├────────────────┼──────────────────────────┤
│ 172.31.0.0/16  │ local                    │
│ 10.0.0.0/16    │ VPC Peering Connection   │
└────────────────┴──────────────────────────┘
```

---

#### Step 4: Update Security Groups

**EC2 in telusko-vpc:**
```
Inbound Rules:
- Type: All Traffic
  Source: 172.31.0.0/16 (or specific security group)
```

**EC2 in default-vpc:**
```
Inbound Rules:
- Type: All Traffic
  Source: 10.0.0.0/16 (or specific security group)
```

---

#### Step 5: Test Connectivity

**From telusko-vpc EC2:**
```bash
# Ping EC2 in default-vpc using private IP
ping 172.31.10.20

# SSH to default-vpc EC2
ssh ec2-user@172.31.10.20
```

**From default-vpc EC2:**
```bash
# Ping EC2 in telusko-vpc using private IP
ping 10.0.1.10

# SSH to telusko-vpc EC2
ssh ec2-user@10.0.1.10
```

---

### VPC Peering Traffic Flow

```mermaid
sequenceDiagram
    participant EC2A as EC2 in VPC A<br/>10.0.1.10
    participant RTA as Route Table A
    participant Peer as VPC Peering<br/>Connection
    participant RTB as Route Table B
    participant EC2B as EC2 in VPC B<br/>172.31.10.20
    
    EC2A->>RTA: Send packet to 172.31.10.20
    RTA->>Peer: Route: 172.31.0.0/16 → Peering
    Peer->>RTB: Forward via AWS network
    RTB->>EC2B: Deliver to destination
    
    EC2B->>RTB: Response to 10.0.1.10
    RTB->>Peer: Route: 10.0.0.0/16 → Peering
    Peer->>RTA: Forward via AWS network
    RTA->>EC2A: Deliver response
    
    Note over EC2A,EC2B: Private communication<br/>over AWS internal network
```

### VPC Peering vs Transit Gateway vs PrivateLink

| Feature | VPC Peering | Transit Gateway | PrivateLink |
|---------|-------------|-----------------|-------------|
| **Use Case** | Connect two VPCs | Hub-and-spoke for many VPCs | Expose services privately |
| **Scalability** | Low (N×(N-1)/2 connections) | High (single hub) | High |
| **Transitive** | No | Yes | N/A |
| **Inter-region** | Yes | Yes | Yes |
| **Cost** | No charge (data transfer only) | Per attachment + data | Per endpoint + data |

---

## Key Concepts Summary

### What Makes a Subnet Public?

A subnet is **public** when:
1. Its route table has a route to an Internet Gateway
2. Resources have public IP addresses (or Elastic IPs)
3. Security Groups and NACLs allow internet traffic

```mermaid
graph TD
    A["Subnet"] --> B{"Route to IGW?"}
    B -->|Yes| C{"Public IP?"}
    B -->|No| D["Private Subnet"]
    C -->|Yes| E["Public Subnet"]
    C -->|No| F["Public Subnet<br/>(but no internet access)"]
    
    style E fill:#4ecca3
    style D fill:#e94560
    style F fill:#ffa500
```

### Internet Connectivity Comparison

| Scenario | IGW | NAT | Access Type |
|----------|-----|-----|-------------|
| Public EC2 with public IP | ✅ | ❌ | Bidirectional |
| Private EC2 | ❌ | ✅ | Outbound only |
| Private EC2 (no NAT) | ❌ | ❌ | No internet |

### Reserved IP Addresses

For any subnet (example: 10.0.0.0/24):

| IP Address | Purpose |
|------------|---------|
| 10.0.0.0 | Network address |
| 10.0.0.1 | VPC router |
| 10.0.0.2 | DNS server |
| 10.0.0.3 | Reserved for future use |
| 10.0.0.255 | Network broadcast |

**Usable IPs:** 256 - 5 = 251

### Common Interview Questions

**Q1: What makes a subnet public?**
> A subnet is public when its route table has a route to an Internet Gateway (0.0.0.0/0 → IGW).

**Q2: Can a private subnet access the internet?**
> Yes, through a NAT Gateway placed in a public subnet.

**Q3: Why place NAT Gateway in a public subnet?**
> Because NAT Gateway needs access to the Internet Gateway to forward traffic to the internet.

**Q4: Can internet initiate connections to private EC2 through NAT?**
> No. NAT Gateway only allows outbound connections initiated from the private subnet.

**Q5: How do two EC2 instances in different subnets communicate?**
> Through their private IP addresses, using the VPC's local route (e.g., 10.0.0.0/16 → local).

**Q6: What's the difference between Security Groups and NACLs?**
> Security Groups are stateful and work at the instance level (allow rules only). NACLs are stateless and work at the subnet level (allow and deny rules).

**Q7: Is VPC Peering transitive?**
> No. If VPC A peers with B, and B peers with C, A cannot automatically communicate with C.

**Q8: Can VPC Peering work across regions?**
> Yes, inter-region VPC Peering is supported.

**Q9: What is a Bastion Host?**
> A Bastion Host (Jump Server) is an EC2 instance in a public subnet used to securely access instances in private subnets.

**Q10: How many IP addresses in 10.0.0.0/24?**
> 2^(32-24) = 2^8 = 256 total IPs. After AWS reserves 5, you have 251 usable IPs.

---

## Quick Reference Diagrams

### Complete VPC Architecture

```mermaid
graph TB
    Internet["☁️ Internet"]
    
    subgraph AWS["AWS Cloud - Region: ap-south-1"]
        subgraph VPC["VPC: my-first-vpc (10.0.0.0/16)"]
            IGW["Internet Gateway<br/>my-first-igw"]
            
            subgraph AZ["Availability Zone: ap-south-1a"]
                subgraph PublicSubnet["Public Subnet: 10.0.0.0/24"]
                    NAT["NAT Gateway<br/>Elastic IP: 13.126.x.x"]
                    BastionEC2["Bastion Host EC2<br/>Public: 13.235.x.x<br/>Private: 10.0.0.10"]
                end
                
                subgraph PrivateSubnet["Private Subnet: 10.0.1.0/24"]
                    AppEC2["Application EC2<br/>Private: 10.0.1.20"]
                    RDS["RDS Database<br/>Private: 10.0.1.100"]
                end
            end
            
            PubRT["Public Route Table<br/>─────────────<br/>10.0.0.0/16 → local<br/>0.0.0.0/0 → igw"]
            PrivRT["Private Route Table<br/>─────────────<br/>10.0.0.0/16 → local<br/>0.0.0.0/0 → nat-gw"]
            
            SG1["Security Group: Web<br/>─────────────<br/>Inbound: 80, 443<br/>from 0.0.0.0/0"]
            SG2["Security Group: App<br/>─────────────<br/>Inbound: 22<br/>from sg-bastion"]
            SG3["Security Group: DB<br/>─────────────<br/>Inbound: 3306<br/>from sg-app"]
            
            NACL_Pub["NACL: Public<br/>─────────────<br/>Allow all"]
            NACL_Priv["NACL: Private<br/>─────────────<br/>Allow all"]
        end
    end
    
    Internet <-->|"HTTPS/HTTP"| IGW
    IGW <--> BastionEC2
    NAT <--> IGW
    AppEC2 -.->|"Updates"| NAT
    BastionEC2 <-->|"SSH"| AppEC2
    AppEC2 <--> RDS
    
    PubRT -.->|"Associated"| PublicSubnet
    PrivRT -.->|"Associated"| PrivateSubnet
    
    SG1 -.-> BastionEC2
    SG2 -.-> AppEC2
    SG3 -.-> RDS
    
    NACL_Pub -.-> PublicSubnet
    NACL_Priv -.-> PrivateSubnet
    
    style VPC fill:#1a1a2e,stroke:#fff,stroke-width:3px
    style PublicSubnet fill:#0f3460
    style PrivateSubnet fill:#16213e
    style IGW fill:#4ecca3
    style NAT fill:#ffd700
```

### Security Layers

```mermaid
graph TB
    User["User Request"]
    
    subgraph VPC["VPC"]
        subgraph Subnet["Subnet"]
            NACL["🛡️ Network ACL<br/>Subnet Level<br/>Stateless"]
            
            subgraph EC2Instance["EC2 Instance"]
                SG["🛡️ Security Group<br/>Instance Level<br/>Stateful"]
                OS["🛡️ OS Firewall"]
                App["Application"]
            end
        end
    end
    
    User --> NACL
    NACL -->|"Inbound Rule Check"| SG
    SG --> OS
    OS --> App
    
    App --> OS2["OS Firewall Check"]
    OS2 --> SG2["SG: Auto-allow<br/>(stateful)"]
    SG2 --> NACL2["NACL: Outbound<br/>Rule Check"]
    NACL2 --> Response["Response"]
    
    style NACL fill:#e94560
    style SG fill:#0f3460
    style App fill:#4ecca3
```

---

## Best Practices

### 1. CIDR Planning
- Plan your CIDR blocks carefully before creating VPCs
- Leave room for growth
- Avoid overlapping CIDR blocks if you plan to peer VPCs
- Use /16 for VPCs, /24 for subnets

### 2. Subnet Design
- Always create subnets in multiple Availability Zones for high availability
- Use public subnets for load balancers, NAT Gateways, and bastion hosts
- Use private subnets for application servers and databases
- Create separate subnets for different tiers (web, app, database)

### 3. Security
- **Least privilege principle**: Only allow necessary traffic
- Use Security Groups for allow rules
- Use NACLs for explicit deny rules (e.g., blocking specific IPs)
- Never place databases in public subnets
- Restrict SSH access to specific IP addresses
- Use Systems Manager Session Manager instead of bastion hosts when possible

### 4. Routing
- Keep route tables simple and well-documented
- Use separate route tables for public and private subnets
- Avoid unnecessary routes

### 5. NAT Gateway
- Place NAT Gateways in public subnets
- For high availability, deploy one NAT Gateway per Availability Zone
- Monitor NAT Gateway data transfer costs

### 6. VPC Peering
- Document all peering connections
- Update route tables on both sides
- Remember peering is not transitive
- Use Transit Gateway for hub-and-spoke architectures with many VPCs

### 7. Naming Conventions
Use clear, consistent names:
```
VPC: prod-vpc-us-east-1
Subnet: prod-public-subnet-1a
Subnet: prod-private-subnet-1a
Route Table: prod-public-rt
Security Group: prod-web-sg
```

---

## Troubleshooting Guide

### Cannot connect to EC2 instance

**Check:**
1. ✅ Instance has public IP (for public subnet)
2. ✅ Security Group allows inbound SSH/RDP
3. ✅ NACL allows inbound and outbound traffic
4. ✅ Route table has route to IGW (for public subnet)
5. ✅ IGW is attached to VPC
6. ✅ Your local firewall allows outbound connections

### Private EC2 cannot access internet

**Check:**
1. ✅ NAT Gateway exists and is in **public** subnet
2. ✅ NAT Gateway has Elastic IP
3. ✅ Private route table has route: 0.0.0.0/0 → NAT Gateway
4. ✅ Public route table has route: 0.0.0.0/0 → IGW
5. ✅ Security Group allows outbound traffic
6. ✅ NACL allows outbound traffic (and ephemeral port responses)

### VPC Peering not working

**Check:**
1. ✅ Peering connection is **accepted** and **active**
2. ✅ CIDR blocks do **not overlap**
3. ✅ Route tables updated on **both sides**
4. ✅ Security Groups allow traffic from peer VPC
5. ✅ NACLs allow traffic from peer VPC

### Bastion host cannot connect to private instance

**Check:**
1. ✅ Both instances in same VPC
2. ✅ Private instance Security Group allows SSH from bastion's Security Group
3. ✅ Using private IP address (not public)
4. ✅ Correct private key file uploaded to bastion
5. ✅ Key file permissions set to 400

---

## Additional Resources

### AWS Documentation
- [VPC User Guide](https://docs.aws.amazon.com/vpc/)
- [VPC Peering Guide](https://docs.aws.amazon.com/vpc/latest/peering/)
- [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

### Useful Tools
- **VPC CIDR Calculator**: [cidr.xyz](https://cidr.xyz/)
- **IP Subnet Calculator**: [subnet-calculator.com](https://www.subnet-calculator.com/)

### Practice Labs
- Build a 3-tier architecture (web, app, database tiers)
- Set up VPC Peering between two accounts
- Configure Transit Gateway for multiple VPCs
- Implement VPC Flow Logs for network monitoring

---

## Glossary

| Term | Definition |
|------|------------|
| **VPC** | Virtual Private Cloud - Your isolated network in AWS |
| **Subnet** | Segment of VPC's IP range |
| **CIDR** | Classless Inter-Domain Routing - IP range notation |
| **IGW** | Internet Gateway - Connects VPC to internet |
| **NAT** | Network Address Translation - Allows private outbound internet |
| **ENI** | Elastic Network Interface - Virtual network card |
| **EIP** | Elastic IP - Static public IPv4 address |
| **SG** | Security Group - Instance-level firewall |
| **NACL** | Network Access Control List - Subnet-level firewall |
| **RT** | Route Table - Defines network traffic routing |
| **Bastion Host** | Jump server in public subnet for accessing private resources |
| **Peering** | Private connection between two VPCs |

---

**Last Updated:** 2024
**Version:** 1.0
