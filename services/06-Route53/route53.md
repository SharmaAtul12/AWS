# AWS Route 53 - Complete Guide

## Table of Contents
1. [What is Route 53?](#what-is-route-53)
2. [Understanding DNS](#understanding-dns)
3. [Route 53 Core Features](#route-53-core-features)
4. [Hosted Zones](#hosted-zones)
5. [DNS Record Types](#dns-record-types)
6. [Routing Policies](#routing-policies)
7. [Project 1: Static Website with Route 53 and EC2](#project-1-static-website-with-route-53-and-ec2)
8. [Project 2: High Availability with Application Load Balancer](#project-2-high-availability-with-application-load-balancer)
9. [DNS Troubleshooting](#dns-troubleshooting)
10. [Best Practices](#best-practices)

---

## What is Route 53?

**Amazon Route 53** is AWS's highly available and scalable Domain Name System (DNS) service. It connects user requests to infrastructure running on AWS (EC2, Load Balancers, S3) or external resources.

### Why is it called "Route 53"?
Port 53 is the standard DNS port. The name reflects Route 53's role in routing DNS queries.

```mermaid
graph LR
    User["👤 User<br/>Enters: www.mywebsite.com"]
    R53["☁️ Route 53<br/>DNS Resolution"]
    Resource["🖥️ AWS Resource<br/>EC2 / ALB / S3"]
    
    User -->|"1. DNS Query"| R53
    R53 -->|"2. Returns IP Address"| User
    User -->|"3. HTTP Request"| Resource
    Resource -->|"4. Website Content"| User
    
    style R53 fill:#FF9900
    style User fill:#232F3E
    style Resource fill:#1B3B6F
```

### Key Point
> **Route 53 does NOT host your website.** It helps users find where your website is hosted.

---

## Understanding DNS

DNS (Domain Name System) is like the phonebook of the internet. It translates human-readable domain names into IP addresses.

### Why Do We Need DNS?

**Without DNS:**
```
User types: 13.201.45.120
```
Hard to remember, not user-friendly.

**With DNS:**
```
User types: www.mywebsite.com
DNS translates to: 13.201.45.120
```
Easy to remember and use.

### How DNS Works

```mermaid
sequenceDiagram
    participant User as 👤 User Browser
    participant Resolver as DNS Resolver
    participant Root as Root DNS Server
    participant TLD as TLD DNS Server (.com)
    participant Auth as Authoritative DNS<br/>(Route 53)
    participant Web as Web Server
    
    User->>Resolver: www.mywebsite.com
    Resolver->>Root: Where is .com?
    Root->>Resolver: Ask TLD server for .com
    Resolver->>TLD: Where is mywebsite.com?
    TLD->>Resolver: Ask Route 53
    Resolver->>Auth: Where is www.mywebsite.com?
    Auth->>Resolver: IP: 13.201.45.120
    Resolver->>User: IP: 13.201.45.120
    User->>Web: HTTP Request to 13.201.45.120
    Web->>User: Website Content
    
    Note over Resolver,Auth: DNS Resolution<br/>(milliseconds)
    Note over User,Web: HTTP Connection<br/>(after DNS resolution)
```

---

## Route 53 Core Features

Route 53 provides six major capabilities:

```mermaid
graph TB
    R53["Amazon Route 53"]
    
    R53 --> F1["1️⃣ Register Domain<br/>Purchase new domains"]
    R53 --> F2["2️⃣ Transfer Domain<br/>Move from other registrars"]
    R53 --> F3["3️⃣ Hosted Zones<br/>Manage DNS records"]
    R53 --> F4["4️⃣ Health Checks<br/>Monitor endpoint health"]
    R53 --> F5["5️⃣ Traffic Flow<br/>Complex routing policies"]
    R53 --> F6["6️⃣ Resolvers<br/>VPC DNS resolution"]
    
    style R53 fill:#FF9900
    style F1 fill:#1B3B6F
    style F2 fill:#1B3B6F
    style F3 fill:#1B3B6F
    style F4 fill:#1B3B6F
    style F5 fill:#1B3B6F
    style F6 fill:#1B3B6F
```

### 1. Register Domain
Purchase and register new domains directly through AWS.

**Example:**
- You want `mywebsite.com`
- Register it through Route 53
- AWS manages the domain registration

### 2. Transfer Domain
Transfer domain management from other registrars (GoDaddy, Namecheap, etc.) to Route 53.

**Important:** You can keep your domain registered elsewhere and only use Route 53 for DNS management.

### 3. Create Hosted Zones
Container that stores DNS records for your domain.

**Types:**
- **Public Hosted Zone**: For internet-facing resources
- **Private Hosted Zone**: For resources within VPCs

### 4. Configure Health Checks
Monitor whether your application endpoints are healthy.

**Example:**
- Server A: Healthy ✅
- Server B: Unhealthy ❌
- Route 53 directs traffic only to healthy endpoints

### 5. Configure Traffic Flow
Visual editor for complex routing policies based on:
- Geographic location
- Latency
- Weighted distribution
- Failover

### 6. Configure Resolvers
Manage DNS queries between AWS VPCs and external networks.

**Use cases:**
- **Inbound Endpoint**: On-premises network resolves AWS DNS names
- **Outbound Endpoint**: VPC forwards DNS queries to on-premises DNS

---

## Hosted Zones

A **Hosted Zone** is a container for DNS records that tells Route 53 how to respond to DNS queries for a domain.

```mermaid
graph TB
    subgraph HZ["Hosted Zone: mywebsite.com"]
        NS["NS Records<br/>Nameservers"]
        SOA["SOA Record<br/>Start of Authority"]
        A1["A Record<br/>mywebsite.com → 13.201.45.120"]
        A2["A Record<br/>api.mywebsite.com → 13.201.45.121"]
        CNAME["CNAME Record<br/>www → mywebsite.com"]
        MX["MX Record<br/>Mail servers"]
    end
    
    style HZ fill:#232F3E
    style NS fill:#FF9900
    style SOA fill:#FF9900
    style A1 fill:#1B3B6F
    style A2 fill:#1B3B6F
    style CNAME fill:#1B3B6F
    style MX fill:#1B3B6F
```

### Public vs Private Hosted Zones

| Feature | Public Hosted Zone | Private Hosted Zone |
|---------|-------------------|---------------------|
| **Purpose** | Route internet traffic | Route traffic within VPC |
| **Accessible from** | Anywhere on internet | Only associated VPCs |
| **Example** | www.mywebsite.com | database.internal |
| **Use case** | Public-facing websites | Internal services, databases |

### DNS Records in Hosted Zone

| Record Type | Purpose | Example |
|-------------|---------|---------|
| **A** | Domain → IPv4 | mywebsite.com → 192.0.2.1 |
| **AAAA** | Domain → IPv6 | mywebsite.com → 2001:0db8::1 |
| **CNAME** | Domain → Another domain | www → mywebsite.com |
| **Alias** | AWS resource routing | mywebsite.com → ALB |
| **MX** | Mail server routing | Email routing |
| **TXT** | Text information | Verification, SPF records |
| **NS** | Nameserver delegation | DNS authority |

---

## DNS Record Types

### A Record (Address Record)
Maps a domain to an **IPv4 address**.

```
mywebsite.com.    300    IN    A    13.201.45.120
```

### AAAA Record
Maps a domain to an **IPv6 address**.

```
mywebsite.com.    300    IN    AAAA    2001:0db8:85a3::8a2e:0370:7334
```

### CNAME Record (Canonical Name)
Maps one domain name to another domain name.

```
www.mywebsite.com.    300    IN    CNAME    mywebsite.com.
```

**Limitation:** Cannot create CNAME for the root domain (zone apex).

### Alias Record (AWS-specific)
Special Route 53 record type that maps to AWS resources.

**Advantages over CNAME:**
- Can be used for root domain
- No charge for queries
- Automatic updates if resource IP changes

```mermaid
graph LR
    Domain["mywebsite.com"]
    Alias["Alias Record"]
    ALB["Application<br/>Load Balancer"]
    CF["CloudFront<br/>Distribution"]
    S3["S3 Website<br/>Bucket"]
    
    Domain --> Alias
    Alias --> ALB
    Alias --> CF
    Alias --> S3
    
    style Domain fill:#FF9900
    style Alias fill:#1B3B6F
    style ALB fill:#232F3E
    style CF fill:#232F3E
    style S3 fill:#232F3E
```

**Supported AWS Resources:**
- Application Load Balancer (ALB)
- Network Load Balancer (NLB)
- CloudFront distributions
- S3 website endpoints
- Elastic Beanstalk environments
- Another Route 53 record in the same hosted zone

---

## Routing Policies

Route 53 provides multiple routing policies to control how DNS queries are answered.

```mermaid
graph TB
    Query["DNS Query"]
    
    Query --> Simple["Simple Routing<br/>Single resource"]
    Query --> Weighted["Weighted Routing<br/>Traffic distribution"]
    Query --> Latency["Latency-based<br/>Lowest latency"]
    Query --> Failover["Failover Routing<br/>Active-passive"]
    Query --> Geo["Geolocation<br/>Location-based"]
    Query --> GeoProx["Geoproximity<br/>Distance + bias"]
    Query --> Multi["Multivalue Answer<br/>Multiple IPs"]
    Query --> IP["IP-based<br/>Source IP routing"]
    
    style Query fill:#FF9900
    style Simple fill:#1B3B6F
    style Weighted fill:#1B3B6F
    style Latency fill:#1B3B6F
    style Failover fill:#1B3B6F
    style Geo fill:#1B3B6F
    style GeoProx fill:#1B3B6F
    style Multi fill:#1B3B6F
    style IP fill:#1B3B6F
```

### 1. Simple Routing
Routes traffic to a single resource.

**Use case:** Single server hosting a website.

```
mywebsite.com → 13.201.45.120
```

### 2. Weighted Routing
Distributes traffic based on assigned weights.

**Example:**
- Server A: 70% traffic (weight: 70)
- Server B: 30% traffic (weight: 30)

**Use case:** Blue-green deployments, A/B testing.

```mermaid
graph LR
    Users["100 Users"]
    R53["Route 53<br/>Weighted Routing"]
    ServerA["Server A<br/>Weight: 70"]
    ServerB["Server B<br/>Weight: 30"]
    
    Users --> R53
    R53 -->|"~70 users"| ServerA
    R53 -->|"~30 users"| ServerB
    
    style R53 fill:#FF9900
```

### 3. Latency-based Routing
Routes users to the region with the lowest network latency.

**Use case:** Global applications with servers in multiple regions.

```mermaid
graph TB
    User1["User in India"]
    User2["User in USA"]
    R53["Route 53<br/>Latency Routing"]
    Mumbai["EC2 in Mumbai<br/>Low latency for India"]
    Virginia["EC2 in Virginia<br/>Low latency for USA"]
    
    User1 --> R53
    User2 --> R53
    R53 -->|"Lower latency"| Mumbai
    R53 -->|"Lower latency"| Virginia
    
    style R53 fill:#FF9900
```

### 4. Failover Routing
Active-passive failover for disaster recovery.

**Components:**
- **Primary**: Main resource
- **Secondary**: Backup resource

Route 53 uses health checks to determine availability.

```mermaid
sequenceDiagram
    participant User
    participant R53 as Route 53
    participant Primary as Primary Server
    participant Secondary as Secondary Server
    participant HC as Health Check
    
    HC->>Primary: Health check
    Primary-->>HC: ❌ Unhealthy
    
    User->>R53: DNS Query
    R53->>HC: Check primary health
    HC->>R53: Primary unhealthy
    R53->>User: Return secondary IP
    User->>Secondary: Connect to backup
    
    Note over R53,Secondary: Automatic failover
```

### 5. Geolocation Routing
Routes users based on their geographic location.

**Use case:** 
- Localized content
- Restrict content distribution
- Load balancing by region

**Example:**
- Users in Europe → EU server
- Users in Asia → Asia server
- Default → US server

### 6. Geoproximity Routing
Routes based on geographic proximity with optional bias.

**Bias:** Expand or shrink the geographic region.

### 7. Multivalue Answer Routing
Returns multiple IP addresses (up to 8) for DNS queries.

**Use case:** Simple load distribution with health checks.

### 8. IP-based Routing
Routes traffic based on the user's source IP address.

**Use case:** Route specific IP ranges to specific endpoints.

---

## Project 1: Static Website with Route 53 and EC2

This project demonstrates how to host a static website using:
- Domain registered with **Namecheap**
- DNS managed by **Route 53**
- Website hosted on **EC2 with Nginx**

### Architecture Overview

```mermaid
graph TB
    User["👤 User<br/>Types: atulsharma.me"]
    Browser["🌐 Browser"]
    
    subgraph "DNS Resolution"
        Resolver["DNS Resolver"]
        Registry["TLD Registry (.me)"]
        R53["Amazon Route 53<br/>Authoritative DNS"]
    end
    
    subgraph "Domain Registration"
        Namecheap["Namecheap<br/>Domain Registrar<br/>atulsharma.me"]
    end
    
    subgraph "AWS Cloud"
        subgraph VPC["VPC: 10.0.0.0/16"]
            subgraph PublicSubnet["Public Subnet: 10.0.0.0/24"]
                IGW["Internet Gateway"]
                EC2["EC2 Instance<br/>Elastic IP: 3.26.231.162<br/>Nginx Web Server"]
            end
        end
    end
    
    User --> Browser
    Browser -->|"1. DNS Query"| Resolver
    Resolver -->|"2. Where is .me?"| Registry
    Registry -->|"3. Ask Route 53"| Resolver
    Resolver -->|"4. Query NS servers"| R53
    R53 -->|"5. A Record: 3.26.231.162"| Resolver
    Resolver -->|"6. Return IP"| Browser
    Browser -->|"7. HTTP Request"| EC2
    EC2 -->|"8. HTML Response"| Browser
    
    Namecheap -.->|"NS Delegation"| R53
    
    style R53 fill:#FF9900
    style Namecheap fill:#FF4F00
    style EC2 fill:#1B3B6F
    style VPC fill:#232F3E
```

### Understanding the Components

#### 1. Domain Registration vs DNS Management

```mermaid
graph LR
    subgraph Responsibilities
        A["Domain Registration<br/>(Namecheap)"]
        B["DNS Management<br/>(Route 53)"]
        C["Web Hosting<br/>(EC2 + Nginx)"]
    end
    
    A -->|"Different"| B
    B -->|"Different"| C
    
    style A fill:#FF4F00
    style B fill:#FF9900
    style C fill:#1B3B6F
```

| Service | Responsibility |
|---------|----------------|
| **Namecheap** | Domain registration, renewal, ownership |
| **Route 53** | DNS hosting, DNS records, nameservers |
| **EC2** | Hosting the application/website |
| **Nginx** | Web server serving HTML/CSS/JS |

**Key Concept:** You can keep your domain registered with Namecheap while using Route 53 for DNS management.

### Step-by-Step Implementation

#### Step 1: Create a Hosted Zone in Route 53

**Configuration:**
```yaml
Domain name: atulsharma.me
Description: My personal static website hosted on AWS EC2
Type: Public hosted zone
```

**What AWS Creates Automatically:**

```
NS (Nameserver) Records:
  ns-1276.awsdns-31.org
  ns-1625.awsdns-11.co.uk
  ns-510.awsdns-63.com
  ns-902.awsdns-48.net

SOA (Start of Authority) Record:
  ns-1276.awsdns-31.org. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400
```

**Important:** Copy these four nameservers. You'll need them for Namecheap.

---

#### Step 2: Configure Nameservers in Namecheap

This is the most critical step - **DNS Delegation**.

```mermaid
graph LR
    subgraph Before
        NC1["Namecheap<br/>Manages registration<br/>AND DNS"]
    end
    
    subgraph After
        NC2["Namecheap<br/>Manages registration"]
        R53_2["Route 53<br/>Manages DNS"]
    end
    
    NC1 --> NC2
    NC2 -.->|"Delegates DNS<br/>authority"| R53_2
    
    style NC1 fill:#FF4F00
    style NC2 fill:#FF4F00
    style R53_2 fill:#FF9900
```

**In Namecheap:**
1. Go to Domain List → Manage → atulsharma.me
2. Find **Nameservers** section
3. Select **Custom DNS**
4. Enter the four Route 53 nameservers:

```
Nameserver 1: ns-1276.awsdns-31.org
Nameserver 2: ns-1625.awsdns-11.co.uk
Nameserver 3: ns-510.awsdns-63.com
Nameserver 4: ns-902.awsdns-48.net
```

5. Save changes

**What Happens:**
- Domain registration: Still with Namecheap
- DNS authority: Transferred to Route 53

**DNS Propagation:** May take up to 48 hours, but often completes within minutes to hours.

---

#### Step 3: Launch EC2 Instance

**Configuration:**
```yaml
Name: My-Static-Website
AMI: Ubuntu Server or Amazon Linux
Instance Type: t2.micro (free tier eligible)
Key Pair: Create/download key pair
Network Settings:
  VPC: Default or custom
  Subnet: Public subnet
  Auto-assign Public IP: Enable
```

**Security Group Rules:**

| Type | Protocol | Port | Source | Purpose |
|------|----------|------|--------|---------|
| SSH | TCP | 22 | My IP | SSH access |
| HTTP | TCP | 80 | 0.0.0.0/0 | Web traffic |

---

#### Step 4: Allocate Elastic IP

**Why Elastic IP?**

```mermaid
graph TB
    subgraph "Without Elastic IP"
        EC2_1["EC2 Instance<br/>Public IP: 13.201.45.120"]
        Stop1["Stop Instance"]
        Start1["Start Instance"]
        EC2_2["EC2 Instance<br/>Public IP: 13.201.50.200"]
        
        EC2_1 --> Stop1
        Stop1 --> Start1
        Start1 --> EC2_2
        
        Problem1["❌ IP Address Changed!<br/>DNS record is now wrong"]
        EC2_2 --> Problem1
    end
    
    subgraph "With Elastic IP"
        EIP["Elastic IP: 3.26.231.162"]
        EC2_3["EC2 Instance"]
        Stop2["Stop Instance"]
        Start2["Start Instance"]
        EC2_4["EC2 Instance"]
        
        EIP --> EC2_3
        EC2_3 --> Stop2
        Stop2 --> Start2
        Start2 --> EC2_4
        EIP --> EC2_4
        
        Success["✅ IP Remains Same!"]
        EC2_4 --> Success
    end
    
    style Problem1 fill:#ff4444
    style Success fill:#44ff44
```

**Allocate Elastic IP:**
1. AWS Console → EC2 → Elastic IPs
2. Allocate Elastic IP address
3. Associate with your EC2 instance

**Result:** `3.26.231.162` (example)

**Cost Warning:** AWS charges for public IPv4 addresses, including Elastic IPs. Check current pricing.

---

#### Step 5: Install Nginx and Deploy Website

**Connect to EC2:**
```bash
ssh -i my-keypair.pem ec2-user@3.26.231.162
```

**Install Nginx (Amazon Linux):**
```bash
# Update packages
sudo yum update -y

# Install Nginx
sudo amazon-linux-extras install nginx1 -y

# Start Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Check status
sudo systemctl status nginx
```

**Install Nginx (Ubuntu):**
```bash
# Update packages
sudo apt update

# Install Nginx
sudo apt install nginx -y

# Start Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

**Create Your Website:**
```bash
# Navigate to web root
cd /usr/share/nginx/html/

# Create your index.html
sudo nano index.html
```

**Example HTML:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Atul Sharma</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        .container {
            text-align: center;
            padding: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }
        h1 { font-size: 3em; margin: 0; }
        p { font-size: 1.5em; margin: 20px 0; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Welcome to Atul Sharma's Website</h1>
        <p>Hosted on AWS EC2 with Route 53</p>
        <p>🚀 Learning AWS Cloud</p>
    </div>
</body>
</html>
```

**Test with IP:**
```
http://3.26.231.162
```

Should display your website! ✅

---

#### Step 6: Create DNS Records in Route 53

**A Record for Root Domain:**

```yaml
Record name: (leave blank for root domain)
Record type: A - Routes traffic to an IPv4 address
Value: 3.26.231.162
TTL: 300 seconds
Routing policy: Simple routing
```

**Result:** `atulsharma.me → 3.26.231.162`

**CNAME Record for www:**

```yaml
Record name: www
Record type: CNAME - Routes traffic to another domain name
Value: atulsharma.me
TTL: 300 seconds
Routing policy: Simple routing
```

**Result:** `www.atulsharma.me → atulsharma.me → 3.26.231.162`

**Complete DNS Records:**

```mermaid
graph TB
    Root["atulsharma.me"]
    WWW["www.atulsharma.me"]
    IP["3.26.231.162<br/>EC2 Elastic IP"]
    
    Root -->|"A Record"| IP
    WWW -->|"CNAME"| Root
    Root --> IP
    
    style Root fill:#FF9900
    style WWW fill:#FF9900
    style IP fill:#1B3B6F
```

---

#### Step 7: Verify DNS Resolution

**Test DNS propagation:**

```bash
# Check nameservers
nslookup -type=ns atulsharma.me

# Check A record
nslookup atulsharma.me

# Check with specific DNS server (Cloudflare)
nslookup atulsharma.me 1.1.1.1

# Check with Google DNS
nslookup atulsharma.me 8.8.8.8

# Check directly with Route 53 nameserver
nslookup atulsharma.me ns-510.awsdns-63.com
```

**Expected output:**
```
Server:  ns-510.awsdns-63.com
Address:  2600:9000:5301:fe00::1

Name:    atulsharma.me
Address: 3.26.231.162
```

---

#### Step 8: Test the Website

**Open in browser:**
```
http://atulsharma.me
http://www.atulsharma.me
```

**Common Issues:**

| Issue | Cause | Solution |
|-------|-------|----------|
| Browser redirects to HTTPS | Chrome auto-upgrade | Use `http://` explicitly |
| Connection timeout | Security Group | Allow port 80 from 0.0.0.0/0 |
| DNS not resolving | Propagation delay | Wait and check with `nslookup` |
| 404 Not Found | Wrong DNS record | Verify A record points to correct IP |
| Nginx not running | Service stopped | `sudo systemctl start nginx` |

---

### Complete Traffic Flow

```mermaid
sequenceDiagram
    participant User as 👤 User Browser
    participant ISP as ISP DNS Resolver
    participant Registry as .me TLD Server
    participant R53 as Route 53<br/>Authoritative DNS
    participant EC2 as EC2 Instance<br/>3.26.231.162
    participant Nginx as Nginx Web Server
    
    User->>ISP: What is atulsharma.me?
    ISP->>Registry: Where is atulsharma.me?
    Registry->>ISP: Ask Route 53 nameservers
    ISP->>R53: What is atulsharma.me?
    R53->>ISP: A Record: 3.26.231.162
    ISP->>User: IP is 3.26.231.162
    
    Note over User,ISP: DNS Resolution Complete
    
    User->>EC2: HTTP GET / (to 3.26.231.162:80)
    EC2->>Nginx: Forward request
    Nginx->>Nginx: Read index.html
    Nginx->>EC2: HTML content
    EC2->>User: HTTP 200 OK + HTML
    
    Note over User,Nginx: Website Displayed
```

### DNS Propagation Timeline

```mermaid
gantt
    title DNS Propagation Timeline
    dateFormat mm:ss
    axisFormat %M:%S
    
    section Namecheap
    Change nameservers : done, ns1, 00:00, 01:00
    
    section Route 53
    Receive NS delegation : done, ns2, 01:00, 02:00
    
    section DNS Resolvers
    Cloudflare (1.1.1.1) : done, cf, 02:00, 10:00
    Google DNS (8.8.8.8) : done, goog, 10:00, 120:00
    
    section Full Propagation
    Complete worldwide : done, full, 02:00, 2880:00
```

**Timeline:**
- 0-5 minutes: Namecheap processes NS change
- 5-30 minutes: Some DNS resolvers update
- 2-48 hours: Full worldwide propagation

---

## Project 2: High Availability with Application Load Balancer

This project extends the basic setup by adding:
- **Application Load Balancer (ALB)** for traffic distribution
- **Multiple EC2 instances** across Availability Zones
- **Target Groups** for health checks
- **High availability architecture**

### Why Use a Load Balancer?

```mermaid
graph TB
    subgraph "Without Load Balancer"
        Users1["1000 Users"]
        R53_1["Route 53"]
        EC2_Single["Single EC2<br/>😰 Overloaded!"]
        
        Users1 --> R53_1
        R53_1 --> EC2_Single
        
        Problem["❌ Problems:<br/>- Single point of failure<br/>- Performance bottleneck<br/>- No redundancy"]
        EC2_Single --> Problem
    end
    
    subgraph "With Load Balancer"
        Users2["1000 Users"]
        R53_2["Route 53"]
        ALB["Application<br/>Load Balancer<br/>😊 Distributes load"]
        EC2_A["EC2 Instance A<br/>~500 users"]
        EC2_B["EC2 Instance B<br/>~500 users"]
        
        Users2 --> R53_2
        R53_2 --> ALB
        ALB --> EC2_A
        ALB --> EC2_B
        
        Success["✅ Benefits:<br/>- High availability<br/>- Load distribution<br/>- Auto failover"]
        EC2_B --> Success
    end
    
    style Problem fill:#ff4444
    style Success fill:#44ff44
    style ALB fill:#FF9900
```

### Architecture Overview

```mermaid
graph TB
    Internet["☁️ Internet<br/>Users"]
    
    subgraph "AWS Cloud - Region: ap-south-1"
        R53["Amazon Route 53<br/>Alias Record"]
        
        subgraph VPC["VPC: 10.0.0.0/16"]
            IGW["Internet Gateway"]
            
            subgraph "Availability Zone 1A"
                subgraph PublicSubnet1["Public Subnet: 10.0.0.0/24"]
                    NAT1["NAT Gateway"]
                end
                
                subgraph PrivateSubnet1["Private Subnet: 10.0.2.0/24"]
                    EC2_1A["EC2 Instance<br/>Nginx<br/>10.0.2.10"]
                end
            end
            
            subgraph "Availability Zone 1B"
                subgraph PublicSubnet2["Public Subnet: 10.0.3.0/24"]
                    ALB["Application<br/>Load Balancer<br/>route53-lb-xxx.elb.amazonaws.com"]
                end
                
                subgraph PrivateSubnet2["Private Subnet: 10.0.4.0/24"]
                    EC2_1B["EC2 Instance<br/>Nginx<br/>10.0.4.10"]
                end
            end
            
            TG["Target Group<br/>Health Checks"]
            
            PubRT["Public Route Table<br/>0.0.0.0/0 → IGW"]
            PrivRT["Private Route Table<br/>0.0.0.0/0 → NAT"]
        end
    end
    
    Internet --> R53
    R53 -->|"Alias"| ALB
    IGW <--> ALB
    ALB <--> TG
    TG -.->|"Health Check"| EC2_1A
    TG -.->|"Health Check"| EC2_1B
    TG --> EC2_1A
    TG --> EC2_1B
    
    EC2_1A -.->|"Outbound"| NAT1
    EC2_1B -.->|"Outbound"| NAT1
    NAT1 --> IGW
    
    PubRT -.-> PublicSubnet1
    PubRT -.-> PublicSubnet2
    PrivRT -.-> PrivateSubnet1
    PrivRT -.-> PrivateSubnet2
    
    style VPC fill:#232F3E,stroke:#fff,stroke-width:3px
    style ALB fill:#FF9900
    style TG fill:#1B3B6F
    style R53 fill:#FF9900
    style EC2_1A fill:#1B3B6F
    style EC2_1B fill:#1B3B6F
```

### Key Components Explained

#### 1. Availability Zones (AZs)

**What are they?**
Isolated locations within an AWS Region with independent power, cooling, and networking.

```mermaid
graph TB
    Region["AWS Region<br/>ap-south-1 (Mumbai)"]
    
    Region --> AZ1["Availability Zone 1A<br/>Isolated Data Center"]
    Region --> AZ2["Availability Zone 1B<br/>Isolated Data Center"]
    Region --> AZ3["Availability Zone 1C<br/>Isolated Data Center"]
    
    AZ1 -->|"If AZ1 fails"| Down["❌ Resources in AZ1<br/>become unavailable"]
    AZ2 -->|"AZ2 continues"| Up["✅ Resources in AZ2<br/>remain available"]
    
    style Down fill:#ff4444
    style Up fill:#44ff44
```

**Why distribute across AZs?**
- High availability
- Fault tolerance
- Disaster recovery

#### 2. Application Load Balancer (ALB)

**Operating Layer:** Layer 7 (Application Layer)

**Capabilities:**
- HTTP/HTTPS routing
- Path-based routing
- Host-based routing
- SSL/TLS termination
- WebSocket support

**ALB Requirement:**
- Must be in at least **2 subnets** in **different Availability Zones**
- For internet-facing ALB, use **public subnets**

```mermaid
graph LR
    Request["HTTP Request<br/>/api/users"]
    ALB["Application<br/>Load Balancer"]
    TG1["Target Group:<br/>API Servers"]
    TG2["Target Group:<br/>Web Servers"]
    
    Request --> ALB
    ALB -->|"Path: /api/*"| TG1
    ALB -->|"Path: /*"| TG2
    
    style ALB fill:#FF9900
```

#### 3. Target Group

**Purpose:** Collection of targets (EC2 instances, containers, IP addresses) that ALB routes traffic to.

**Features:**
- Health checks
- Load balancing algorithms
- Sticky sessions
- Deregistration delay

```mermaid
graph TB
    ALB["Application<br/>Load Balancer"]
    
    subgraph TG["Target Group: route53-target-group"]
        HC["Health Check<br/>GET /<br/>Every 30s"]
        
        EC2_1["EC2 Instance 1<br/>10.0.2.10<br/>Status: Healthy ✅"]
        EC2_2["EC2 Instance 2<br/>10.0.4.10<br/>Status: Healthy ✅"]
        EC2_3["EC2 Instance 3<br/>10.0.2.20<br/>Status: Unhealthy ❌"]
    end
    
    ALB --> TG
    HC -.->|"Check"| EC2_1
    HC -.->|"Check"| EC2_2
    HC -.->|"Check"| EC2_3
    
    TG -->|"Route traffic"| EC2_1
    TG -->|"Route traffic"| EC2_2
    TG -.->|"No traffic"| EC2_3
    
    style ALB fill:#FF9900
    style EC2_1 fill:#44ff44
    style EC2_2 fill:#44ff44
    style EC2_3 fill:#ff4444
```

**Health Check Configuration:**
```yaml
Protocol: HTTP
Path: /
Port: 80
Healthy threshold: 2 consecutive successes
Unhealthy threshold: 2 consecutive failures
Timeout: 5 seconds
Interval: 30 seconds
Success codes: 200
```

---

### Step-by-Step Implementation

#### Step 1: Create VPC and Subnets

**Create VPC:**
```yaml
Name: route53-vpc
IPv4 CIDR: 10.0.0.0/16
IPv6: No IPv6 CIDR block
Tenancy: Default
```

**Create Subnets:**

| Subnet Name | AZ | Type | CIDR | Purpose |
|-------------|----|----|------|---------|
| public-subnet-dns | ap-south-1a | Public | 10.0.0.0/24 | NAT Gateway |
| private-subnet-dns | ap-south-1a | Private | 10.0.2.0/24 | EC2 Instance |
| public-subnet-dns2 | ap-south-1b | Public | 10.0.3.0/24 | ALB |
| private-subnet-dns2 | ap-south-1b | Private | 10.0.4.0/24 | EC2 Instance (optional) |

**Note:** The instructor's demonstration placed EC2 in the first public subnet initially. For production, EC2 instances should be in private subnets.

---

#### Step 2: Create Internet Gateway

```yaml
Name: internet-gateway-dns
```

**Attach to VPC:**
1. Select the Internet Gateway
2. Actions → Attach to VPC
3. Select `route53-vpc`

---

#### Step 3: Configure Route Tables

**Public Route Table:**
```yaml
Name: public-route-table-dns

Routes:
  - Destination: 10.0.0.0/16
    Target: local
  - Destination: 0.0.0.0/0
    Target: internet-gateway-dns

Subnet Associations:
  - public-subnet-dns (10.0.0.0/24)
  - public-subnet-dns2 (10.0.3.0/24)
```

**Private Route Table (optional for this demo):**
```yaml
Name: private-route-table-dns

Routes:
  - Destination: 10.0.0.0/16
    Target: local
  - Destination: 0.0.0.0/0
    Target: nat-gateway (if created)

Subnet Associations:
  - private-subnet-dns (10.0.2.0/24)
```

---

#### Step 4: Launch EC2 Instance

**Configuration:**
```yaml
Name: route53-web-server
AMI: Amazon Linux 2 or Ubuntu
Instance Type: t2.micro
Key Pair: Create/select key pair

Network Settings:
  VPC: route53-vpc
  Subnet: public-subnet-dns (or private if using private architecture)
  Auto-assign Public IP: Enable (if in public subnet)

Security Group:
  Name: route53-web-sg
  Inbound Rules:
    - Type: SSH, Port: 22, Source: My IP
    - Type: HTTP, Port: 80, Source: 0.0.0.0/0
```

**Install Nginx and Deploy Website:**
```bash
# Connect via SSH
ssh -i keypair.pem ec2-user@<PUBLIC-IP>

# Install Nginx
sudo yum update -y
sudo amazon-linux-extras install nginx1 -y
sudo systemctl start nginx
sudo systemctl enable nginx

# Create custom page
echo "<h1>Server 1 - Availability Zone 1A</h1>" | sudo tee /usr/share/nginx/html/index.html
```

**Test:** `http://<EC2-PUBLIC-IP>`

**Optional:** Launch a second EC2 instance in `public-subnet-dns2` (AZ 1B) for true multi-AZ setup.

---

#### Step 5: Create Target Group

**Configuration:**
```yaml
Target type: Instances
Target group name: route53-target-group
Protocol: HTTP
Port: 80
VPC: route53-vpc

Health check settings:
  Protocol: HTTP
  Path: /
  Port: traffic port
  Healthy threshold: 2
  Unhealthy threshold: 2
  Timeout: 5 seconds
  Interval: 30 seconds
  Success codes: 200

Register targets:
  - Select your EC2 instance(s)
  - Port: 80
  - Click "Include as pending below"
```

**Result:** Target group with registered instances.

---

#### Step 6: Create Application Load Balancer

**Basic Configuration:**
```yaml
Name: route53-load-balancer
Scheme: Internet-facing
IP address type: IPv4

Network mapping:
  VPC: route53-vpc
  Availability Zones:
    - ap-south-1a: public-subnet-dns
    - ap-south-1b: public-subnet-dns2
```

**Security Groups:**
```yaml
Create new security group:
  Name: route53-alb-sg
  Inbound Rules:
    - Type: HTTP, Port: 80, Source: 0.0.0.0/0
    - Type: HTTPS, Port: 443, Source: 0.0.0.0/0 (for future SSL)
```

**Listener Configuration:**
```yaml
Protocol: HTTP
Port: 80
Default action:
  Type: Forward to target group
  Target group: route53-target-group
```

**Important Error:** If you see "At least 2 subnets must be specified":
- Ensure you have subnets in **2 different Availability Zones**
- Both subnets must be **public subnets** (for internet-facing ALB)

**Result:** ALB DNS name like `route53-load-balancer-123456789.ap-south-1.elb.amazonaws.com`

---

#### Step 7: Test Load Balancer

**Copy ALB DNS name:**
```
route53-load-balancer-123456789.ap-south-1.elb.amazonaws.com
```

**Open in browser:**
```
http://route53-load-balancer-123456789.ap-south-1.elb.amazonaws.com
```

**Expected:** Your website should load! ✅

**Check target health:**
1. EC2 Console → Target Groups
2. Select `route53-target-group`
3. Targets tab
4. Verify targets show "Healthy" status

```mermaid
graph LR
    Browser["Browser"]
    ALB["ALB DNS<br/>route53-lb-xxx.elb.amazonaws.com"]
    TG["Target Group"]
    EC2["EC2 Instance<br/>Nginx"]
    
    Browser -->|"HTTP GET"| ALB
    ALB --> TG
    TG -->|"Forward"| EC2
    EC2 -->|"HTML Response"| Browser
    
    style ALB fill:#FF9900
    style EC2 fill:#44ff44
```

---

#### Step 8: Create Route 53 Alias Record

**Why Alias instead of CNAME?**

| Feature | CNAME | Alias |
|---------|-------|-------|
| Works at root domain | ❌ No | ✅ Yes |
| AWS resource aware | ❌ No | ✅ Yes |
| Query charges | ✅ Yes | ✅ No (free) |
| Auto IP updates | ❌ No | ✅ Yes |

**Create Alias Record:**

```yaml
Record name: (leave blank for root) or www
Record type: A - Routes traffic to an IPv4 address and some AWS resources
Alias: Toggle ON

Route traffic to:
  - Alias to Application and Classic Load Balancer
  - Region: ap-south-1
  - Load Balancer: route53-load-balancer-xxx.ap-south-1.elb.amazonaws.com

Routing policy: Simple routing
Evaluate target health: Yes (recommended)
```

**Result:**
```
atulsharma.me → ALB → Target Group → EC2 Instances
```

---

#### Step 9: Test Complete Architecture

**Open your domain:**
```
http://atulsharma.me
```

**Expected:** Website loads through the Load Balancer! 🎉

**What's happening behind the scenes:**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant R53 as Route 53
    participant ALB as Application<br/>Load Balancer
    participant TG as Target Group
    participant EC2_A as EC2 Instance A
    participant EC2_B as EC2 Instance B
    participant HC as Health Check
    
    HC->>EC2_A: Check health
    EC2_A-->>HC: 200 OK ✅
    HC->>EC2_B: Check health
    EC2_B-->>HC: 200 OK ✅
    
    User->>R53: DNS Query: atulsharma.me
    R53->>User: Alias: ALB DNS
    User->>ALB: HTTP Request
    ALB->>TG: Which target?
    TG->>ALB: Both healthy
    ALB->>EC2_A: Forward request
    EC2_A->>ALB: HTML response
    ALB->>User: Return response
    
    Note over User,EC2_B: Next request may go<br/>to EC2 Instance B
```

---

### Complete Traffic Flow with Load Balancer

```mermaid
graph TB
    User["👤 User Browser"]
    
    subgraph "1. DNS Resolution"
        ISP["DNS Resolver"]
        R53["Route 53<br/>atulsharma.me"]
        Alias["Alias Record<br/>Points to ALB"]
    end
    
    subgraph "2. Load Balancing"
        ALB["Application Load Balancer<br/>route53-lb-xxx.elb.amazonaws.com"]
        TG["Target Group<br/>Health Checks"]
    end
    
    subgraph "3. Application Servers"
        EC2_1["EC2 Instance 1<br/>AZ 1A<br/>Nginx"]
        EC2_2["EC2 Instance 2<br/>AZ 1B<br/>Nginx"]
    end
    
    User -->|"1. What is atulsharma.me?"| ISP
    ISP -->|"2. Query"| R53
    R53 -->|"3. Return Alias"| Alias
    Alias -->|"4. ALB DNS"| ISP
    ISP -->|"5. IP of ALB"| User
    
    User -->|"6. HTTP Request"| ALB
    ALB -->|"7. Check health"| TG
    TG -->|"8. Route to healthy target"| ALB
    ALB -->|"9. Forward request"| EC2_1
    ALB -.->|"Or"| EC2_2
    
    EC2_1 -->|"10. HTML Response"| ALB
    ALB -->|"11. Return to user"| User
    
    style R53 fill:#FF9900
    style ALB fill:#FF9900
    style TG fill:#1B3B6F
    style EC2_1 fill:#1B3B6F
    style EC2_2 fill:#1B3B6F
```

---

### Why This Architecture is Better

```mermaid
graph TB
    subgraph "Before: Single EC2"
        Issue1["Single Point of Failure<br/>❌ If EC2 fails, website is down"]
        Issue2["No Load Distribution<br/>❌ All traffic to one server"]
        Issue3["No Health Checks<br/>❌ Can't detect failures"]
        Issue4["Manual Scaling<br/>❌ Hard to add more servers"]
    end
    
    subgraph "After: ALB + Multiple EC2"
        Benefit1["High Availability<br/>✅ Automatic failover to healthy instances"]
        Benefit2["Load Distribution<br/>✅ Traffic spread across servers"]
        Benefit3["Health Monitoring<br/>✅ Unhealthy instances removed"]
        Benefit4["Easy Scaling<br/>✅ Add/remove instances easily"]
        Benefit5["Multi-AZ Resilience<br/>✅ Survives AZ failures"]
    end
    
    style Issue1 fill:#ff4444
    style Issue2 fill:#ff4444
    style Issue3 fill:#ff4444
    style Issue4 fill:#ff4444
    style Benefit1 fill:#44ff44
    style Benefit2 fill:#44ff44
    style Benefit3 fill:#44ff44
    style Benefit4 fill:#44ff44
    style Benefit5 fill:#44ff44
```

---

### Optional: Add NAT Gateway for Private Subnets

If you move EC2 instances to private subnets (recommended for production):

**Create NAT Gateway:**
```yaml
Name: nat-gateway-dns
Subnet: public-subnet-dns (must be public!)
Elastic IP: Allocate new
```

**Update Private Route Table:**
```yaml
Routes:
  - Destination: 10.0.0.0/16
    Target: local
  - Destination: 0.0.0.0/0
    Target: nat-gateway-dns
```

**Benefit:** Private EC2 instances can download updates but cannot receive unsolicited inbound connections.

---

## DNS Troubleshooting

### Common Issues and Solutions

#### 1. DNS Not Resolving

**Symptoms:**
```
nslookup atulsharma.me
Server failed
```

**Checks:**
```bash
# 1. Verify nameservers are correct
nslookup -type=ns atulsharma.me

# Should return AWS nameservers:
# ns-1276.awsdns-31.org
# ns-1625.awsdns-11.co.uk
# etc.

# 2. Query Route 53 directly
nslookup atulsharma.me ns-510.awsdns-63.com

# 3. Check with different DNS resolvers
nslookup atulsharma.me 1.1.1.1  # Cloudflare
nslookup atulsharma.me 8.8.8.8  # Google
```

**Solutions:**
- Wait for DNS propagation (up to 48 hours)
- Verify nameservers in domain registrar
- Check Route 53 hosted zone records
- Clear local DNS cache: `ipconfig /flushdns` (Windows) or `sudo dscacheutil -flushcache` (Mac)

---

#### 2. Website Not Loading After DNS Resolves

**Symptoms:**
- DNS resolves to correct IP
- But website doesn't load

**Checks:**
```bash
# 1. Test IP directly
curl -I http://3.26.231.162

# 2. Check if EC2 is reachable
ping 3.26.231.162

# 3. Test port 80
telnet 3.26.231.162 80

# 4. Check ALB DNS
curl -I http://route53-lb-xxx.elb.amazonaws.com
```

**Common causes:**
1. **Security Group**: Doesn't allow HTTP (port 80) from 0.0.0.0/0
2. **NACL**: Blocking traffic at subnet level
3. **Nginx not running**: `sudo systemctl status nginx`
4. **Wrong subnet**: EC2 in private subnet without proper routing
5. **Target unhealthy**: Check target group health

---

#### 3. Browser Redirects to HTTPS

**Symptoms:**
- Type `http://atulsharma.me`
- Browser changes to `https://atulsharma.me`
- Connection fails

**Causes:**
- Chrome/Firefox auto-upgrade to HTTPS
- HSTS preload list
- Previous HTTPS connection cached

**Solutions:**
```bash
# 1. Use explicit HTTP
http://atulsharma.me

# 2. Test with curl
curl -I http://atulsharma.me

# 3. Use incognito/private browsing

# 4. Clear browser cache and site data

# 5. Eventually, configure proper HTTPS with SSL certificate
```

---

#### 4. Load Balancer Creation Fails

**Error:** "At least 2 subnets must be specified"

**Causes:**
- Both subnets in same AZ
- Selected private subnet for internet-facing ALB
- Only one subnet selected

**Solution:**
```yaml
Requirement: Select at least 2 subnets in different Availability Zones

For internet-facing ALB:
  - Subnet 1: public-subnet-dns (AZ: ap-south-1a)
  - Subnet 2: public-subnet-dns2 (AZ: ap-south-1b)
```

---

#### 5. Targets Showing Unhealthy

**Symptoms:**
- Target group shows "Unhealthy" status
- ALB returns 503 Service Unavailable

**Checks:**
```bash
# 1. Check if Nginx is running on target
sudo systemctl status nginx

# 2. Test health check path directly
curl http://TARGET-PRIVATE-IP/

# 3. Check target Security Group
# Must allow HTTP from ALB Security Group

# 4. Check NACL rules
```

**Health check configuration:**
```yaml
Health check path: /
Expected status: 200
Healthy threshold: 2
Unhealthy threshold: 2
Timeout: 5 seconds
Interval: 30 seconds
```

**Common causes:**
1. Health check path returns 404
2. Security Group doesn't allow ALB traffic
3. Nginx not running
4. Application crashed
5. Port mismatch (target listens on different port)

---

## Best Practices

### 1. DNS Configuration

✅ **Do:**
- Use **Alias records** for AWS resources (ALB, CloudFront, S3)
- Set appropriate **TTL values** (300-3600 seconds for dynamic resources)
- Create **health checks** for critical endpoints
- Use **weighted routing** for gradual deployments
- Implement **failover routing** for disaster recovery

❌ **Don't:**
- Use CNAME for root domain (use Alias instead)
- Set TTL too high (makes changes slow to propagate)
- Skip health checks for production workloads
- Expose database endpoints in public hosted zones

---

### 2. High Availability

```mermaid
graph TB
    subgraph "Production Best Practices"
        MultiAZ["Deploy across<br/>multiple AZs"]
        MultiRegion["Consider<br/>multi-region<br/>for critical apps"]
        HealthChecks["Configure<br/>health checks"]
        AutoScaling["Use Auto Scaling<br/>Groups"]
        Monitoring["Set up CloudWatch<br/>alarms"]
    end
    
    style MultiAZ fill:#44ff44
    style MultiRegion fill:#44ff44
    style HealthChecks fill:#44ff44
    style AutoScaling fill:#44ff44
    style Monitoring fill:#44ff44
```

**Architecture checklist:**
- [ ] ALB in at least 2 AZs
- [ ] EC2 instances in private subnets
- [ ] NAT Gateway in each AZ (for high availability)
- [ ] Health checks configured
- [ ] Auto Scaling Group for dynamic scaling
- [ ] CloudWatch monitoring and alarms

---

### 3. Security

**Network Security:**
```yaml
ALB Security Group:
  Inbound:
    - HTTP (80) from 0.0.0.0/0
    - HTTPS (443) from 0.0.0.0/0
  Outbound:
    - All traffic to target instances

EC2 Security Group:
  Inbound:
    - HTTP (80) from ALB Security Group
    - SSH (22) from Bastion Host SG (private subnet)
  Outbound:
    - HTTPS (443) to 0.0.0.0/0 (for updates)
```

**Domain Security:**
- Enable **Domain Lock** in registrar
- Use **MFA** on AWS account
- Implement **Route 53 Resolver DNS Firewall** for query filtering
- Configure **DNSSEC** for DNS security

---

### 4. Cost Optimization

| Resource | Cost Consideration |
|----------|-------------------|
| **Route 53 Hosted Zone** | $0.50/month per hosted zone |
| **DNS Queries** | $0.40 per million queries (first 1B/month) |
| **Health Checks** | $0.50 per health check/month |
| **ALB** | $0.0225/hour + $0.008/LCU-hour |
| **NAT Gateway** | $0.045/hour + data processing charges |
| **Elastic IP** | Charged when not associated or when instance stopped |

**Optimization tips:**
- Delete unused hosted zones
- Use Alias records (free queries) instead of CNAME
- Delete unused health checks
- Right-size ALB (consider NLB for simple TCP)
- Delete ALB and NAT Gateway when not needed
- Release unassociated Elastic IPs

---

### 5. Monitoring and Logging

**CloudWatch Metrics:**
- Route 53 health check status
- ALB request count
- ALB target response time
- ALB HTTP 4xx/5xx errors
- Target group healthy/unhealthy host count

**CloudWatch Alarms:**
```yaml
Alarm 1:
  Metric: UnHealthyHostCount
  Threshold: >= 1
  Action: SNS notification

Alarm 2:
  Metric: TargetResponseTime
  Threshold: > 1 second
  Action: SNS notification

Alarm 3:
  Metric: HTTPCode_Target_5XX_Count
  Threshold: > 10
  Action: SNS notification
```

**Route 53 Query Logging:**
```yaml
Enable query logging:
  - Logs all DNS queries
  - Sent to CloudWatch Logs
  - Useful for troubleshooting and analysis
```

---

## Key Concepts Summary

### Route 53 vs Domain Registrar

```mermaid
graph LR
    subgraph "Domain Registrar (Namecheap)"
        Reg["Domain Registration<br/>Domain Ownership<br/>Renewal Management"]
    end
    
    subgraph "Route 53"
        DNS["DNS Management<br/>Hosted Zones<br/>DNS Records<br/>Health Checks"]
    end
    
    subgraph "EC2/ALB"
        Host["Application Hosting<br/>Web Server<br/>Actual Content"]
    end
    
    Reg -.->|"Delegates DNS<br/>via NS records"| DNS
    DNS -->|"Points to"| Host
    
    style Reg fill:#FF4F00
    style DNS fill:#FF9900
    style Host fill:#1B3B6F
```

**Remember:** These are three separate responsibilities!

---

### DNS Record Types Summary

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | IPv4 address | example.com → 192.0.2.1 |
| **AAAA** | IPv6 address | example.com → 2001:0db8::1 |
| **CNAME** | Alias to another domain | www → example.com |
| **Alias** | AWS resource routing | example.com → ALB |
| **MX** | Mail servers | Email routing |
| **TXT** | Text information | SPF, DKIM, verification |
| **NS** | Nameservers | DNS delegation |
| **SOA** | Zone authority | Administrative info |

---

### Load Balancer Types Comparison

| Feature | Application LB | Network LB | Classic LB |
|---------|---------------|------------|------------|
| **Layer** | Layer 7 | Layer 4 | Layer 4/7 |
| **Protocol** | HTTP, HTTPS, gRPC | TCP, UDP, TLS | TCP, SSL/TLS, HTTP, HTTPS |
| **Use case** | Web applications | High performance, low latency | Legacy (not recommended) |
| **Path routing** | ✅ Yes | ❌ No | ❌ No |
| **Host routing** | ✅ Yes | ❌ No | ❌ No |
| **WebSocket** | ✅ Yes | ✅ Yes | ❌ No |
| **Static IP** | ❌ No | ✅ Yes (via EIP) | ❌ No |
| **Alias record** | ✅ Yes | ✅ Yes | ✅ Yes |

---

## Additional Resources

### AWS Documentation
- [Route 53 Developer Guide](https://docs.aws.amazon.com/route53/)
- [Application Load Balancer Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
- [DNS Best Practices](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-dns.html)

### Useful Commands

**DNS Testing:**
```bash
# Check nameservers
nslookup -type=ns example.com

# Check A record
nslookup example.com

# Check with specific DNS server
nslookup example.com 8.8.8.8

# Detailed DNS query
dig example.com

# Trace DNS resolution
dig +trace example.com

# Check all records
dig example.com ANY
```

**Windows Commands:**
```cmd
# Flush DNS cache
ipconfig /flushdns

# Display DNS cache
ipconfig /displaydns

# Check DNS
nslookup example.com
```

**Linux Commands:**
```bash
# Flush DNS cache (Ubuntu)
sudo systemd-resolve --flush-caches

# Check DNS
nslookup example.com

# Test HTTP connectivity
curl -I http://example.com

# Check port
telnet example.com 80
```

---

## Project Comparison

### Project 1 vs Project 2

```mermaid
graph TB
    subgraph "Project 1: Basic Setup"
        P1_User["User"] --> P1_R53["Route 53<br/>A Record"]
        P1_R53 --> P1_EC2["Single EC2<br/>Nginx"]
        
        P1_Pros["✅ Simple<br/>✅ Low cost<br/>✅ Easy to understand"]
        P1_Cons["❌ Single point of failure<br/>❌ No load distribution<br/>❌ Manual scaling"]
    end
    
    subgraph "Project 2: Production-Ready"
        P2_User["User"] --> P2_R53["Route 53<br/>Alias Record"]
        P2_R53 --> P2_ALB["Application<br/>Load Balancer"]
        P2_ALB --> P2_TG["Target Group<br/>Health Checks"]
        P2_TG --> P2_EC2_1["EC2 Instance 1<br/>AZ 1A"]
        P2_TG --> P2_EC2_2["EC2 Instance 2<br/>AZ 1B"]
        
        P2_Pros["✅ High availability<br/>✅ Auto failover<br/>✅ Load distribution<br/>✅ Health monitoring<br/>✅ Easy scaling"]
        P2_Cons["❌ Higher cost<br/>❌ More complex<br/>❌ More resources to manage"]
    end
    
    style P1_Pros fill:#44ff44
    style P1_Cons fill:#ff4444
    style P2_Pros fill:#44ff44
    style P2_Cons fill:#ff4444
```

| Aspect | Project 1 | Project 2 |
|--------|-----------|-----------|
| **Components** | Route 53 + EC2 | Route 53 + ALB + Target Group + Multiple EC2 |
| **Availability** | Single AZ | Multi-AZ |
| **Cost** | Low | Medium-High |
| **Scalability** | Manual | Easy (add to target group) |
| **Fault Tolerance** | None | High |
| **Complexity** | Simple | Moderate |
| **Use Case** | Learning, testing | Production workloads |

---

## Next Steps

### 1. Enable HTTPS
Configure SSL/TLS certificate using AWS Certificate Manager:
- Request certificate
- Validate domain ownership
- Add HTTPS listener to ALB
- Redirect HTTP to HTTPS

### 2. Implement Auto Scaling
Create Auto Scaling Group:
- Define launch template
- Set min/max instances
- Configure scaling policies
- Attach to target group

### 3. Add CloudFront CDN
Improve global performance:
- Create CloudFront distribution
- Origin: ALB or S3
- Update Route 53 Alias to CloudFront
- Enable caching

### 4. Set Up Monitoring
Implement comprehensive monitoring:
- CloudWatch dashboards
- Route 53 health checks
- ALB access logs
- VPC Flow Logs
- SNS notifications for alarms

### 5. Implement CI/CD
Automate deployments:
- AWS CodePipeline
- AWS CodeBuild
- AWS CodeDeploy
- Blue-green or canary deployments

---

## Glossary

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System - Translates domain names to IP addresses |
| **Route 53** | AWS's DNS and domain registration service |
| **Hosted Zone** | Container for DNS records for a domain |
| **A Record** | Maps domain to IPv4 address |
| **Alias Record** | AWS-specific record type for routing to AWS resources |
| **ALB** | Application Load Balancer - Layer 7 load balancer |
| **Target Group** | Collection of targets that ALB routes traffic to |
| **Health Check** | Monitoring mechanism to check endpoint availability |
| **Availability Zone** | Isolated location within AWS Region |
| **Elastic IP** | Static public IPv4 address |
| **TTL** | Time To Live - How long DNS record is cached |
| **DNS Propagation** | Time for DNS changes to spread worldwide |
| **Nameserver** | DNS server that holds authoritative records |
| **TLD** | Top-Level Domain (.com, .org, .me, etc.) |

---

**Last Updated:** 2024
**Version:** 1.0

**Projects Completed:**
- ✅ Project 1: Static website with Route 53 and EC2
- ✅ Project 2: High availability architecture with ALB

**Domain Used:** atulsharma.me
**AWS Services:** Route 53, EC2, VPC, Application Load Balancer, Target Groups
