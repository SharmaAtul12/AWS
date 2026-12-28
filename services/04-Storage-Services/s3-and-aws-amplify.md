# Amazon S3 and AWS Amplify - Complete Guide

## 1. What is Amazon S3?

**Amazon S3 (Simple Storage Service)** is an AWS object storage service that allows us to store and retrieve data over the internet.

Think of S3 as a cloud-based storage system, similar to Google Drive, but designed for applications, businesses, and developers.

```mermaid
graph LR
    A[User/Application] -->|Upload Files| B[Amazon S3]
    B -->|Store Data| C[S3 Bucket]
    C -->|Contains| D[Objects/Files]
    B -->|Retrieve Files| A
```

### S3 Bucket Structure

```mermaid
graph TD
    A[my-website-bucket] --> B[profile.jpg]
    A --> C[resume.pdf]
    A --> D[video.mp4]
    A --> E[index.html]
    A --> F[database-backup.sql]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Bucket** = Container for storing objects  
**Object** = Actual file stored in S3

---

## 2. Types of Data You Can Store in S3

Almost any type of file can be stored in S3:

| Category | Examples |
|----------|----------|
| **Images** | JPG, PNG, WebP |
| **Videos** | MP4, MOV |
| **Documents** | PDF, DOCX, TXT |
| **Audio** | MP3, WAV |
| **Backups** | Database backups, application backups |
| **Static Website Files** | HTML, CSS, JavaScript |
| **Data Files** | CSV, JSON, XML |
| **Application Data** | Logs, reports, user uploads |

> **Important:** S3 stores data as objects, not as traditional files inside a file system.

---

## 3. Important S3 Concepts

| Concept | Meaning |
|---------|---------|
| **Bucket** | Container for storing objects |
| **Object** | Actual file stored in S3 |
| **Object Key** | Unique name/path identifying an object |
| **Region** | AWS geographical location where bucket is created |
| **Versioning** | Keeps multiple versions of an object |
| **Permissions** | Controls who can access bucket and objects |
| **Lifecycle Policy** | Automatically moves or deletes objects based on rules |

---

## 4. Important Features of S3

```mermaid
mindmap
  root((Amazon S3 Features))
    Scalability
      Virtually unlimited storage
    Durability
      99.999999999% (11 nines)
    Availability
      Highly available storage
    Security
      Encryption
      Access control
    Versioning
      Recover previous versions
    Lifecycle Management
      Reduce storage costs
```

---

## 5. Real-World Example: MERN Application

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (React)
    participant BE as Backend (Node.js/Express)
    participant S3 as Amazon S3 Bucket
    participant DB as MongoDB
    
    U->>FE: Upload profile picture
    FE->>BE: Send image file
    BE->>S3: Upload image
    S3-->>BE: Return image URL
    BE->>DB: Store image URL
    DB-->>BE: Confirm saved
    BE-->>FE: Success response
    FE-->>U: Display updated profile
```

**Key Point:** We don't store actual images inside MongoDB—only the S3 URL or object key.

---

## 6. Bucket Versioning

**Bucket Versioning** allows you to maintain multiple versions of the same file in an S3 bucket.

```mermaid
graph LR
    A[profile.jpg] -->|Upload v1| B[Version 1]
    A -->|Update & Upload| C[Version 2]
    A -->|Update & Upload| D[Version 3]
    
    B -->|Can Recover| E[Previous Versions]
    C -->|Can Recover| E
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

### When Versioning is Disabled
- S3 won't maintain multiple versions of objects
- Overwriting a file replaces the previous version permanently
- Accidentally deleted files cannot be recovered

### When Versioning is Enabled
- S3 keeps multiple versions of each object
- Protection against accidental deletion or overwriting
- Can recover previous versions anytime

---

## 7. S3 Object Lock

**S3 Object Lock** prevents objects from being deleted or overwritten for a specified period or indefinitely.

```mermaid
graph TD
    A[Database Backup] -->|Upload to S3| B[S3 Bucket with Object Lock]
    B -->|Set Retention| C[30 Days Lock Period]
    C -->|During Lock| D[Cannot Delete]
    C -->|During Lock| E[Cannot Overwrite]
    C -->|After 30 Days| F[Lock Expires]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Types of Object Lock
1. **Governance Mode:** Authorized users with special permissions can bypass the lock
2. **Compliance Mode:** Nobody can delete or overwrite the protected object during its retention period, including the AWS account root user

> **Important:** Object Lock requires Bucket Versioning to be enabled.

---

## 8. S3 Transfer Acceleration

**S3 Transfer Acceleration** speeds up file transfers between geographically distant users and S3 buckets using AWS Edge Locations and the AWS global network.

### Without Transfer Acceleration

```mermaid
graph LR
    A[User in India] -->|Long-distance<br/>internet route| B[S3 Bucket in US]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

### With Transfer Acceleration

```mermaid
graph LR
    A[User in India] -->|Fast connection| B[Nearby AWS<br/>Edge Location]
    B -->|AWS Global<br/>Network| C[S3 Bucket in US]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
```

**Use Cases:**
- Large file uploads/downloads
- Geographically distributed users
- Video uploads from distant locations

---

## 9. S3 Regional Service and Availability Zones

S3 is a **regional service**, meaning you create buckets in a specific AWS Region. However, S3 Standard automatically stores data across multiple Availability Zones (AZs) within that region.

```mermaid
graph TD
    A[Mumbai Region ap-south-1] --> B[Your S3 Bucket]
    B -->|Automatic<br/>Replication| C[AZ 1]
    B -->|Automatic<br/>Replication| D[AZ 2]
    B -->|Automatic<br/>Replication| E[AZ 3]
    
    C -->|AZ 1 Fails| F[X Failed]
    D -->|Still Active| G[✓ Data Available]
    E -->|Still Active| H[✓ Data Available]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
    style G fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
    style H fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Key Points
- S3 is a **regional service**
- S3 Standard provides **multi-AZ redundancy automatically**
- You don't configure replication across AZs yourself
- **Exception:** S3 One Zone-IA stores data in a single AZ

| Service | Storage Architecture |
|---------|---------------------|
| **EBS** | Availability Zone specific |
| **S3 Standard** | Automatically stores data across multiple AZs |
| **EFS** | Regional file storage across multiple AZs |

---

## 10. Five Important Characteristics of S3

```mermaid
mindmap
  root((S3 Characteristics))
    Object Storage
      Stores data as objects
      Contains data + metadata + key
    Globally Unique Bucket Names
      No duplicate names allowed
      Across all AWS accounts
    Regional Service
      Select specific AWS Region
      Data stored in that region
    Max Object Size 5 TB
      Single object up to 5 TB
      Use Multipart Upload for >5 GB
    High Durability & Scalability
      99.999999999% durability
      Automatic scaling
```

### Multipart Upload

```mermaid
graph TD
    A[10 GB Video File] -->|Split into parts| B[Part 1: 2 GB]
    A -->|Split into parts| C[Part 2: 2 GB]
    A -->|Split into parts| D[Part 3: 2 GB]
    A -->|Split into parts| E[Part 4: 2 GB]
    A -->|Split into parts| F[Part 5: 2 GB]
    
    B -->|Upload| G[S3 Bucket]
    C -->|Upload| G
    D -->|Upload| G
    E -->|Upload| G
    F -->|Upload| G
    
    G -->|Combine| H[Complete 10 GB File]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style G fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style H fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

> **Interview Tip:** Don't confuse 5 GB and 5 TB.  
> - 5 GB = Maximum size for a single PUT upload  
> - 5 TB = Maximum size of an S3 object

---

## 11. S3 Storage Classes

```mermaid
graph TD
    A[S3 Storage Classes] --> B[Frequently Accessed]
    A --> C[Infrequently Accessed]
    A --> D[Archive Storage]
    
    B --> E[S3 Standard]
    B --> F[S3 Express One Zone]
    B --> G[S3 Intelligent-Tiering]
    
    C --> H[S3 Standard-IA]
    C --> I[S3 One Zone-IA]
    
    D --> J[S3 Glacier Instant Retrieval]
    D --> K[S3 Glacier Flexible Retrieval]
    D --> L[S3 Glacier Deep Archive]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:4px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Comparison Table

| Storage Class | Best For | AZ Storage | Retrieval Time | Cost |
|--------------|----------|------------|----------------|------|
| **S3 Standard** | Frequent access | Multiple AZs | Instant | $$$ |
| **S3 Intelligent-Tiering** | Changing access patterns | Multiple AZs | Automatic | Auto-optimized |
| **S3 Express One Zone** | Very high performance | Single AZ | Milliseconds | $$$$ |
| **S3 Standard-IA** | Occasional access | Multiple AZs | Instant | $$ |
| **S3 One Zone-IA** | Re-creatable, occasional data | Single AZ | Instant | $ |
| **Glacier Instant Retrieval** | Few times/year, need immediately | Multiple AZs | Milliseconds | $ |
| **Glacier Flexible Retrieval** | Backups, disaster recovery | Multiple AZs | Minutes–hours | $ |
| **Glacier Deep Archive** | Long-term archives | Multiple AZs | Hours | $ (Lowest) |

---

## 12. S3 Storage Classes - Detailed Breakdown

### Frequently Accessed Data

#### S3 Standard
- Used for data accessed regularly
- High availability and performance
- Stores data across multiple AZs
- **Example:** Images, videos, files used regularly by your application

#### S3 Express One Zone
- Extremely fast data access
- Single-digit millisecond latency
- Stores data in a single AZ
- **Example:** Performance-critical applications

#### S3 Intelligent-Tiering
- AWS automatically monitors access patterns
- Moves data between tiers automatically
- **Example:** Files with unpredictable access patterns

### Infrequently Accessed Data

#### S3 Standard-IA (Infrequent Access)
- Accessed occasionally
- Cheaper than S3 Standard
- Retrieval charges apply
- Multiple AZs
- **Example:** Old reports, monthly backups

#### S3 One Zone-IA
- Infrequently accessed data
- Cheaper than Standard-IA
- Single AZ only
- Risk of data loss if AZ is destroyed
- **Example:** Secondary backups, re-creatable data

---

## 13. S3 Glacier Storage Classes (Archival)

```mermaid
graph LR
    A[Archive Data] --> B{How Quickly<br/>Need Access?}
    B -->|Immediate| C[Glacier Instant<br/>Retrieval]
    B -->|Minutes-Hours| D[Glacier Flexible<br/>Retrieval]
    B -->|Hours OK| E[Glacier Deep<br/>Archive]
    
    C -->|Cost| F[$$]
    D -->|Cost| G[$]
    E -->|Cost| H[$ Lowest]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style C fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style E fill:#d13212,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Glacier Instant Retrieval
- Data accessed a few times per year
- Instant retrieval in milliseconds
- **Example:** Old medical images, documents

### Glacier Flexible Retrieval
- Backup and archive data rarely accessed
- Retrieval takes minutes to hours
- **Example:** Company database backups for disaster recovery

### Glacier Deep Archive
- Very long-term archival
- Lowest-cost S3 storage
- Retrieval takes hours
- **Example:** Government records, legal documents, old company records

---

## 14. Use Case: Static Website Hosting with S3

```mermaid
sequenceDiagram
    participant D as Developer
    participant S3 as S3 Bucket
    participant U as User/Browser
    
    D->>S3: 1. Create bucket
    D->>S3: 2. Enable static website hosting
    D->>S3: 3. Upload index.html, error.html
    D->>S3: 4. Disable Block Public Access
    D->>S3: 5. Add bucket policy (Allow GetObject)
    S3-->>D: 6. Return website endpoint
    U->>S3: 7. Access website URL
    S3-->>U: 8. Serve HTML/CSS/JS files
```

### Steps to Deploy Static Website

1. **Create S3 Bucket**
2. **Enable Static Website Hosting** (in Properties)
3. **Upload Files** (index.html, error.html, CSS, JS)
4. **Configure Permissions** (Disable Block Public Access)
5. **Add Bucket Policy:**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
  }]
}
```

6. **Get Website Endpoint** (from Properties)
7. **Access Website** via the S3 endpoint

### Bucket Policy Explanation

| Field | Meaning |
|-------|---------|
| **Version** | Policy language version |
| **Effect: Allow** | Allows the requested action |
| **Principal: *** | Allows everyone (public access) |
| **Action: s3:GetObject** | Allows users to read/download objects |
| **Resource** | Specifies which bucket objects are accessible |

> **Important:** Replace `YOUR-BUCKET-NAME` with your actual bucket name.

### How It Works

```mermaid
graph LR
    A[User opens website URL] --> B[S3 Static Website Endpoint]
    B --> C[index.html]
    B --> D[style.css]
    B --> E[script.js]
    C --> F[Website displayed in browser]
    D --> F
    E --> F
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:3px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style F fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

### Key Points
- S3 can host **static websites** (HTML, CSS, JavaScript)
- No EC2 instance or server management required
- Does **not** support server-side processing (Node.js, PHP)
- S3 endpoint uses HTTP (not HTTPS by default)
- Use **CloudFront** for HTTPS

---

## 15. Use Case: Static Website with AWS Amplify

**AWS Amplify** is a fully managed service that simplifies deploying and hosting web applications.

```mermaid
sequenceDiagram
    participant D as Developer
    participant S3 as S3 Bucket
    participant AMP as AWS Amplify
    participant U as User
    
    D->>S3: 1. Create bucket
    D->>S3: 2. Upload website files
    D->>S3: 3. Enable static website hosting
    D->>AMP: 4. Open Amplify Console
    D->>AMP: 5. Select "Deploy without Git"
    D->>AMP: 6. Choose S3 bucket
    AMP->>AMP: 7. Auto-configure public access
    AMP->>AMP: 8. Generate deployment
    AMP-->>D: 9. Return HTTPS website URL
    U->>AMP: 10. Access website
    AMP->>S3: 11. Retrieve files
    S3-->>AMP: 12. Return files
    AMP-->>U: 13. Serve website with HTTPS
```

### Steps to Deploy with Amplify

1. **Create S3 Bucket** and upload website files
2. **Enable Static Website Hosting** (in Properties)
3. **Open AWS Amplify**
4. Click **Deploy an application**
5. Select **Deploy without Git**
6. **Choose from S3 bucket**
7. Select your bucket name
8. **Deploy** (Amplify handles the rest)

### What Amplify Automates

```mermaid
mindmap
  root((AWS Amplify<br/>Automates))
    Hosting Configuration
    Deployment & Publishing
    Public Access Setup
    HTTPS Support
    Website URL Generation
    CI/CD Pipeline
```

---

## 16. S3 vs Amplify Hosting Comparison

| Feature | S3 Static Hosting | Amplify Hosting |
|---------|------------------|----------------|
| **Deployment** | Manual configuration | Automated deployment |
| **Bucket Policy** | Manual setup | Auto-configured |
| **Protocol** | HTTP | HTTPS |
| **Hosting Type** | Basic static hosting | Managed web hosting |
| **Git Integration** | Not supported | Supports continuous deployment |
| **Custom Domain** | Manual setup required | Easy custom domain setup |
| **SSL/TLS** | Requires CloudFront | Built-in HTTPS |
| **Deployment Workflow** | Limited | Advanced CI/CD features |

### Architecture Comparison

```mermaid
graph TD
    subgraph "S3 Static Hosting"
    A1[User] -->|HTTP| B1[S3 Website Endpoint]
    B1 --> C1[index.html]
    end
    
    subgraph "Amplify Hosting"
    A2[User] -->|HTTPS| B2[Amplify Hosting URL]
    B2 --> C2[Managed Infrastructure]
    C2 --> D2[S3 or Amplify Storage]
    end
    
    style B1 fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style B2 fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    style C2 fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

## 17. Quick Revision - Key Points to Remember

### S3 Basics
✅ S3 = Simple Storage Service  
✅ Bucket = Container; Object = File  
✅ Used for images, videos, documents, backups, etc.  
✅ Object storage, not block storage like EBS

### Storage Architecture
✅ Regional service with multi-AZ redundancy  
✅ Bucket names must be globally unique  
✅ Maximum object size: **5 TB**  
✅ Use Multipart Upload for files > **5 GB**

### Versioning & Security
✅ Versioning = Protection against accidental deletion  
✅ Object Lock = Prevents deletion/overwrite for a period  
✅ Object Lock requires Versioning enabled

### Storage Classes
✅ **Standard** → Frequent access  
✅ **Intelligent-Tiering** → AWS decides automatically  
✅ **Express One Zone** → Extremely fast access  
✅ **Standard-IA** → Occasional access, multiple AZs  
✅ **One Zone-IA** → Occasional access, single AZ  
✅ **Glacier Instant** → Few times/year, instant retrieval  
✅ **Glacier Flexible** → Backups, minutes-hours retrieval  
✅ **Glacier Deep Archive** → Long-term, hours retrieval

### Static Website Hosting
✅ S3 hosts static websites (HTML, CSS, JS)  
✅ No EC2 instance required  
✅ S3 endpoint = HTTP  
✅ Use CloudFront for HTTPS

### AWS Amplify
✅ Fully managed deployment service  
✅ Automates hosting configuration  
✅ Provides HTTPS by default  
✅ Supports Git-based continuous deployment

---

## 18. Interview One-Liners

**S3:**  
"Amazon S3 is an object storage service that stores data as objects in buckets with 99.999999999% durability across multiple Availability Zones."

**Bucket Versioning:**  
"Bucket Versioning protects against accidental deletion or overwriting by keeping multiple versions of objects."

**Object Lock:**  
"S3 Object Lock prevents deletion or modification of protected object versions and requires Versioning to be enabled."

**Transfer Acceleration:**  
"S3 Transfer Acceleration speeds up long-distance file transfers using AWS Edge Locations and the AWS global network."

**Regional Service:**  
"S3 is a regional service where S3 Standard automatically stores data redundantly across multiple Availability Zones within the selected region."

**Multipart Upload:**  
"Multipart Upload divides large files (>5 GB) into smaller parts and uploads them in parallel for efficiency and reliability."

**Static Website Hosting:**  
"Amazon S3 Static Website Hosting allows hosting static websites by storing HTML, CSS, and JavaScript files in an S3 bucket and serving them through an S3 website endpoint."

**AWS Amplify:**  
"AWS Amplify is a fully managed service that simplifies building, deploying, and hosting web applications without manually managing the hosting infrastructure."

---

## Summary

Amazon S3 is a powerful, scalable, and highly durable object storage service that forms the backbone of many cloud applications. Understanding S3 storage classes, versioning, security features, and deployment options (direct S3 hosting vs. AWS Amplify) is essential for building cost-effective and reliable cloud solutions.

```mermaid
graph TD
    A[Amazon S3] --> B[Storage Classes]
    A --> C[Security Features]
    A --> D[Deployment Options]
    
    B --> B1[Frequent Access]
    B --> B2[Infrequent Access]
    B --> B3[Archive/Glacier]
    
    C --> C1[Versioning]
    C --> C2[Object Lock]
    C --> C3[Bucket Policies]
    
    D --> D1[S3 Static Hosting]
    D --> D2[AWS Amplify]
    
    style A fill:#ff9900,stroke:#232f3e,stroke-width:4px,color:#fff
    style B fill:#3b48cc,stroke:#232f3e,stroke-width:2px,color:#fff
    style C fill:#146eb4,stroke:#232f3e,stroke-width:2px,color:#fff
    style D fill:#859900,stroke:#232f3e,stroke-width:2px,color:#fff
```

---

**Next Topics to Study:**
- S3 Lifecycle Policies
- S3 Cross-Region Replication (CRR)
- S3 Event Notifications
- AWS CloudFront with S3
- S3 Pre-signed URLs
- S3 Server Access Logging
