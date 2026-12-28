# Amazon RDS, Aurora & EC2 Connection - Complete Guide

## 1. What is Amazon RDS?

**Amazon RDS (Relational Database Service)** is a managed database service provided by AWS that handles database administration tasks for you.

### Without RDS (Traditional Way)

```mermaid
graph TD
    A[You Need MySQL] --> B[Install MySQL on Server]
    B --> C[Configure Database]
    C --> D[Manage Backups]
    D --> E[Handle Updates]
    E --> F[Monitor Performance]
    F --> G[Manage Infrastructure]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style G fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

### With RDS (AWS Managed Way)

```mermaid
graph TD
    A[You Need MySQL] --> B[Create RDS Database]
    B --> C[AWS Handles Everything]
    C --> D[✓ Automatic Backups]
    C --> E[✓ Updates & Patches]
    C --> F[✓ Monitoring]
    C --> G[✓ Infrastructure]
    
    H[You] --> I[Focus on Your Application]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style I fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Key Benefits:**
- AWS manages backups, updates, and maintenance
- Easy to scale
- High availability options
- Security features built-in

---

## 2. Your RDS Database Configuration

Here's what you configured when creating your database:

| Setting | Your Selection | Purpose |
|---------|---------------|---------|
| **Engine** | MySQL Community | Database type |
| **Engine Version** | MySQL 8.4.13 | Specific MySQL version |
| **DB Identifier** | atuldb | Unique name for your database |
| **Master Username** | admin | Database login username |
| **Master Password** | (your password) | Database login password |
| **Instance Class** | db.t4g.micro | 2 vCPUs, 1 GiB RAM |
| **Storage Type** | General Purpose SSD (gp2) | Storage performance type |
| **Allocated Storage** | 20 GiB | Storage size |
| **Deployment** | Single-AZ | Runs in one Availability Zone |
| **VPC** | Default VPC | Virtual network |
| **Public Access** | Yes | Can be accessed from internet |

```mermaid
graph TD
    A[RDS Database: atuldb] --> B[MySQL 8.4.13]
    A --> C[db.t4g.micro Instance]
    A --> D[20 GiB Storage]
    A --> E[Single-AZ Deployment]
    A --> F[Default VPC]
    
    C --> G[2 vCPUs]
    C --> H[1 GiB RAM]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## 3. Single-AZ vs Multi-AZ Deployment

### Single-AZ (What You Selected)

```mermaid
graph TD
    A[AWS Region: ap-southeast-2] --> B[Availability Zone 1]
    B --> C[Your RDS Database]
    
    D[If AZ 1 Fails] --> E[Database Unavailable]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Single-AZ Characteristics:**
- Runs in ONE Availability Zone only
- No standby database
- Lower cost
- Good for development and testing
- If AZ fails, database becomes unavailable

### Multi-AZ (Alternative Option)

```mermaid
graph TD
    A[AWS Region: ap-southeast-2] --> B[Availability Zone 1]
    A --> C[Availability Zone 2]
    
    B --> D[Primary Database]
    C --> E[Standby Database]
    
    D -->|Automatic Replication| E
    
    F[If Primary Fails] --> G[Automatic Failover to Standby]
    G --> H[Database Remains Available]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style D fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style H fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Multi-AZ Characteristics:**
- Runs in TWO Availability Zones
- Automatic failover (typically under 35 seconds)
- Higher cost
- Recommended for production
- High availability

---

## 4. Security Groups: The Most Important Concept

This is the key part of your practical! You need to understand how EC2 and RDS communicate securely.

### What You Built

```mermaid
graph LR
    A[EC2 Instance] -->|Wants to Connect| B[RDS Database]
    
    C[EC2 Security Group<br/>SG-EC2] -->|Attached to| A
    D[RDS Security Group<br/>SG-RDS] -->|Attached to| B
    
    D -->|Checks| E{Is Source<br/>SG-EC2?}
    E -->|Yes| F[✓ Allow Connection]
    E -->|No| G[✗ Deny Connection]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style G fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Understanding Security Groups

**Security Group = Virtual Firewall**

Each AWS resource (EC2, RDS) has a security group that controls:
- **Inbound rules:** What traffic can come IN
- **Outbound rules:** What traffic can go OUT

### Your Security Group Configuration

#### EC2 Security Group (SG-EC2)
Allows you to SSH into EC2 and other necessary access.

#### RDS Security Group (SG-RDS)
You added this inbound rule:

| Field | Value | Purpose |
|-------|-------|---------|
| **Type** | MySQL/Aurora | Database connection type |
| **Protocol** | TCP | Transmission protocol |
| **Port** | 3306 | MySQL default port |
| **Source** | SG-EC2 (Security Group ID) | Only EC2 instances with this security group |

```mermaid
graph TD
    subgraph "RDS Security Group Inbound Rules"
    A[Incoming Traffic] --> B{Check Source}
    B -->|From SG-EC2?| C[✓ Allow on Port 3306]
    B -->|From Internet?| D[✗ Deny]
    B -->|From Other SG?| D
    end
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Why Security Group Referencing?

Instead of using IP addresses, you reference the EC2 security group.

**Benefits:**
1. **Dynamic:** If EC2 IP changes, connection still works
2. **Scalable:** Works with multiple EC2 instances using the same security group
3. **Secure:** Only authorized resources can connect

```mermaid
graph TD
    A[EC2 Instance 1<br/>IP: 10.0.1.5] --> B[SG-EC2]
    C[EC2 Instance 2<br/>IP: 10.0.1.8] --> B
    D[EC2 Instance 3<br/>IP: 10.0.1.12] --> B
    
    B -->|All can connect| E[RDS Database]
    
    F[Random Internet User] -->|Cannot connect| E
    
    style B fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style E fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## 5. The Complete Connection Flow

Here's what happens when you connect from EC2 to RDS:

```mermaid
sequenceDiagram
    participant U as You (Developer)
    participant EC2 as EC2 Instance
    participant SG1 as EC2 Security Group
    participant SG2 as RDS Security Group
    participant RDS as RDS Database
    
    U->>EC2: 1. SSH into EC2
    U->>EC2: 2. Run mysql command
    EC2->>SG2: 3. Send connection request to RDS on port 3306
    SG2->>SG2: 4. Check: Is source SG-EC2?
    SG2->>SG2: 5. ✓ Yes, allow
    SG2->>RDS: 6. Forward request to database
    RDS->>RDS: 7. Check credentials (username/password)
    RDS-->>EC2: 8. ✓ Connection established
    EC2-->>U: 9. MySQL prompt ready
    U->>RDS: 10. Execute SQL queries
```

---

## 6. Installing MySQL Client on EC2

Your RDS database runs separately. EC2 needs a tool to communicate with it.

### What You Installed

```bash
sudo dnf install mariadb105 -y
```

**Command Breakdown:**

| Part | Meaning |
|------|---------|
| `sudo` | Execute with admin privileges |
| `dnf` | Package manager (Amazon Linux) |
| `install` | Install a package |
| `mariadb105` | MariaDB 10.5 client |
| `-y` | Automatically confirm (yes) |

### Why MariaDB?

```mermaid
graph LR
    A[MySQL Protocol] --> B[MySQL Server]
    A --> C[MariaDB Client]
    
    C -->|Compatible with| B
    
    D[Your EC2] --> C
    E[Your RDS] --> B
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Important:** You're installing the **client**, not a database server!

- **Client:** Tool to connect to and query a database
- **Server:** The actual database engine (already running on RDS)

---

## 7. Connecting EC2 to RDS

### Your Connection Command

```bash
mysql -h atuldb.cz0uw2s4uxqa.ap-southeast-2.rds.amazonaws.com -P 3306 -u admin -p
```

**Command Breakdown:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `mysql` | - | Launch MySQL client |
| `-h` | `atuldb.cz0uw2s4uxqa.ap-southeast-2.rds.amazonaws.com` | RDS endpoint (hostname) |
| `-P` | `3306` | Port number |
| `-u` | `admin` | Database username |
| `-p` | - | Prompt for password |

### What is the RDS Endpoint?

The **RDS Endpoint** is the address of your database, like a website URL.

```mermaid
graph LR
    A[RDS Endpoint] --> B[atuldb.cz0uw2s4uxqa.ap-southeast-2.rds.amazonaws.com]
    
    B --> C[atuldb: DB Identifier]
    B --> D[ap-southeast-2: AWS Region]
    B --> E[rds.amazonaws.com: RDS Service]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

You can find this endpoint in the **AWS RDS Console** under **Connectivity & security**.

### Connection Process

```mermaid
graph TD
    A[Run mysql command] --> B[EC2 sends request to RDS endpoint]
    B --> C[Request uses port 3306]
    C --> D[RDS Security Group checks source]
    D --> E{Source = SG-EC2?}
    E -->|Yes| F[RDS checks credentials]
    E -->|No| G[Connection Denied]
    F --> H{Credentials correct?}
    H -->|Yes| I[✓ Connection Established]
    H -->|No| J[Access Denied]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style I fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style G fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style J fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## 8. Executing SQL Queries

Once connected, you can run SQL commands directly from your EC2 terminal.

### What You Did

#### Step 1: Create a Database

```sql
CREATE DATABASE atudb;
```

```mermaid
graph LR
    A[MySQL Prompt] -->|CREATE DATABASE atudb| B[RDS Creates Database]
    B --> C[Database: atudb]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

#### Step 2: Select the Database

```sql
USE atudb;
```

Output: `Database changed`

This tells MySQL you want to work inside the `atudb` database.

#### Step 3: Create Tables (Example)

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

#### Step 4: Insert Data (Example)

```sql
INSERT INTO users (name, email) VALUES ('Alok', 'alok@example.com');
```

#### Step 5: Query Data (Example)

```sql
SELECT * FROM users;
```

### SQL Workflow

```mermaid
sequenceDiagram
    participant U as You (on EC2)
    participant RDS as RDS MySQL Database
    
    U->>RDS: CREATE DATABASE atudb
    RDS-->>U: Query OK
    
    U->>RDS: USE atudb
    RDS-->>U: Database changed
    
    U->>RDS: CREATE TABLE users
    RDS-->>U: Query OK
    
    U->>RDS: INSERT INTO users
    RDS-->>U: 1 row affected
    
    U->>RDS: SELECT * FROM users
    RDS-->>U: Return table data
```

---

## 9. Complete Architecture: What You Built

```mermaid
graph TD
    A[You - Developer] -->|SSH| B[Amazon EC2 Instance]
    
    B -->|Has| C[EC2 Security Group<br/>SG-EC2]
    B -->|Installed| D[MariaDB Client]
    
    B -->|Connects via Port 3306| E[Amazon RDS MySQL]
    
    E -->|Has| F[RDS Security Group<br/>SG-RDS]
    E -->|Stores| G[Database: atudb]
    
    F -->|Allows| H[Inbound Rule:<br/>MySQL from SG-EC2]
    
    G -->|Contains| I[Tables]
    I -->|Contains| J[Data Records]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style G fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Three-Tier View

```mermaid
graph TD
    subgraph "Your Interface"
    A[SSH Terminal]
    end
    
    subgraph "Compute Layer"
    B[EC2 Instance]
    C[MySQL Client]
    end
    
    subgraph "Database Layer"
    D[RDS MySQL]
    E[Databases & Tables]
    end
    
    A -->|Connect| B
    B -->|Uses| C
    C -->|Queries| D
    D -->|Manages| E
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## 10. Important Concepts Summary

### Core Components

```mermaid
mindmap
  root((RDS + EC2 Setup))
    EC2
      Virtual Machine
      Runs Applications
      Executes Queries
    RDS
      Managed Database
      Stores Data
      Automatic Backups
    Security Groups
      Virtual Firewall
      Controls Access
      Port 3306
    MySQL Client
      Connection Tool
      MariaDB Compatible
      SQL Query Interface
    RDS Endpoint
      Database Address
      Connection String
      Region Specific
```

### Key Concepts Table

| Concept | Purpose | Example |
|---------|---------|---------|
| **EC2** | Virtual machine to run applications | Your compute instance |
| **RDS** | Managed relational database | MySQL database |
| **Security Group** | Controls network access | Firewall rules |
| **Port 3306** | Default MySQL port | Database connection port |
| **RDS Endpoint** | Address to connect to RDS | `atuldb.cz0uw2s4uxqa...` |
| **MariaDB Client** | Tool to communicate with MySQL | `mysql` command |
| **SQL** | Language to manage databases | CREATE, SELECT, INSERT |

---

## 11. Security Best Practices

### What You Did vs Production Best Practices

| Setting | Your Setup | Production Recommendation |
|---------|-----------|---------------------------|
| **Public Access** | Yes | No (unless necessary) |
| **RDS Inbound Rule** | Correct ✓ (SG-EC2 only) | Same ✓ |
| **Deployment** | Single-AZ | Multi-AZ |
| **Backups** | Enabled ✓ | Enabled ✓ |
| **Encryption** | Enabled ✓ | Always enable ✓ |

### Security Flow

```mermaid
graph TD
    A[Internet] -->|Cannot Access| B[RDS Database]
    C[EC2 with SG-EC2] -->|Can Access| B
    D[Other EC2] -->|Cannot Access| B
    E[Your Home IP] -->|Cannot Access| B
    
    B -->|Protected by| F[RDS Security Group]
    
    style A fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## 12. Common Real-World Architecture

This is how your setup is typically used in production applications:

```mermaid
graph TD
    A[Users] -->|HTTPS| B[Application Load Balancer]
    B -->|Distribute Traffic| C[EC2 Instance 1]
    B -->|Distribute Traffic| D[EC2 Instance 2]
    B -->|Distribute Traffic| E[EC2 Instance 3]
    
    C -->|Connect| F[RDS Multi-AZ MySQL]
    D -->|Connect| F
    E -->|Connect| F
    
    F -->|Primary| G[Availability Zone 1]
    F -->|Standby| H[Availability Zone 2]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Example: Web Application

```mermaid
sequenceDiagram
    participant U as User Browser
    participant LB as Load Balancer
    participant EC2 as EC2 (Node.js App)
    participant RDS as RDS MySQL
    
    U->>LB: GET /users
    LB->>EC2: Forward request
    EC2->>RDS: SELECT * FROM users
    RDS-->>EC2: Return user data
    EC2-->>LB: JSON response
    LB-->>U: Display users
```

---

## 13. Quick Revision - Key Points

### EC2 + RDS Connection
✅ EC2 = Virtual machine where you run applications  
✅ RDS = Managed database service  
✅ Security Groups = Virtual firewalls controlling access  
✅ Port 3306 = MySQL default port  
✅ RDS Endpoint = Database address for connection

### Security Group Configuration
✅ RDS inbound rule allows traffic from EC2 security group  
✅ Use security group referencing instead of IP addresses  
✅ Only EC2 instances with the specified security group can connect  
✅ Port 3306 must be open for MySQL connections

### MySQL Client Installation
✅ Install MariaDB client on EC2 to connect to MySQL RDS  
✅ MariaDB client is compatible with MySQL protocol  
✅ Command: `sudo dnf install mariadb105 -y`  
✅ Client ≠ Server (you're not installing a database on EC2)

### Connection Process
✅ Use `mysql -h <endpoint> -P 3306 -u admin -p`  
✅ RDS checks security group before allowing connection  
✅ Credentials are verified after security check  
✅ Once connected, execute SQL queries directly

### Deployment Options
✅ Single-AZ = One Availability Zone (learning/dev)  
✅ Multi-AZ = Two Availability Zones (production)  
✅ Multi-AZ provides automatic failover  
✅ Single-AZ is cheaper but less reliable

---

## 14. Interview One-Liners

**Amazon RDS:**  
"Amazon RDS is a managed relational database service that automates database administration tasks like backups, patching, and scaling."

**Security Groups:**  
"Security Groups act as virtual firewalls controlling inbound and outbound traffic to AWS resources based on rules you define."

**Security Group Referencing:**  
"Instead of using IP addresses, you can reference another security group as the source, allowing dynamic and scalable access control."

**RDS Endpoint:**  
"The RDS endpoint is the DNS address used to connect applications to the RDS database instance."

**Single-AZ vs Multi-AZ:**  
"Single-AZ runs the database in one Availability Zone for lower cost, while Multi-AZ provides high availability with automatic failover to a standby instance in a different Availability Zone."

**Port 3306:**  
"Port 3306 is the default port for MySQL and MariaDB database connections."

---

## 15. Troubleshooting Common Issues

### Connection Issues

```mermaid
graph TD
    A[Cannot Connect to RDS] --> B{Check Security Group}
    B -->|Correct| C{Check Endpoint}
    B -->|Incorrect| D[Fix Inbound Rules]
    C -->|Correct| E{Check Credentials}
    C -->|Incorrect| F[Verify RDS Endpoint]
    E -->|Correct| G{Check Network}
    E -->|Incorrect| H[Reset Password]
    G -->|VPC Route Issues| I[Check VPC Configuration]
    
    style A fill:#d13212,stroke:#232f3e,stroke-width:3px,color:#fff
    style D fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    style H fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    style I fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Common Errors

| Error | Possible Cause | Solution |
|-------|---------------|----------|
| **Connection timeout** | Security group blocking | Add inbound rule for port 3306 |
| **Access denied** | Wrong credentials | Check username/password |
| **Unknown host** | Wrong endpoint | Verify RDS endpoint in console |
| **Network unreachable** | VPC/subnet issue | Check VPC configuration |

---

## 16. Cost Management (AWS Free Tier)

### Free Tier Limits

```mermaid
graph TD
    A[AWS Free Tier<br/>12 Months] --> B[750 Hours/Month]
    A --> C[20 GB Storage]
    A --> D[20 GB Backups]
    
    B --> E[db.t2.micro or<br/>db.t3.micro or<br/>db.t4g.micro]
    
    C --> F[General Purpose SSD]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Important:** 
- Your configuration (db.t4g.micro, 20 GiB) fits within Free Tier
- After 12 months or if you exceed limits, charges apply
- Always delete resources when finished learning

---

## 17. Cleanup Steps (When Finished)

To avoid charges, delete resources in this order:

```mermaid
graph TD
    A[Start Cleanup] --> B[1. Delete RDS Database]
    B --> C[2. Delete DB Subnet Group]
    C --> D[3. Terminate EC2 Instance]
    D --> E[4. Delete Security Groups]
    E --> F[5. Release Elastic IPs if any]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style F fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## Summary

You've successfully learned how to:

1. ✅ Create an Amazon RDS MySQL database
2. ✅ Configure security groups for secure communication
3. ✅ Launch an EC2 instance
4. ✅ Install MySQL client on EC2
5. ✅ Connect EC2 to RDS using security group referencing
6. ✅ Execute SQL queries from EC2 terminal

This is a fundamental AWS architecture pattern used in real-world applications where:
- **EC2** handles application logic
- **RDS** manages data storage
- **Security Groups** control network access

The most important concept: **Security group referencing** allows dynamic, scalable, and secure connections between AWS resources without hardcoding IP addresses.

---

**Next Topics to Study:**
- RDS Read Replicas
- RDS Automated Backups and Snapshots
- Aurora MySQL (High Performance)
- Database Parameter Groups
- RDS Performance Insights
- RDS Proxy for Connection Pooling
