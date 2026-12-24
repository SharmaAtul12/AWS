# AWS Load Balancers

## Overview

Think of the three AWS Load Balancers as three different traffic managers. All three distribute incoming traffic, but they inspect different things before deciding where to send that traffic.

Understanding these load balancers requires knowledge of the OSI layer model, as each operates at a different layer.

---

## 1. Application Load Balancer (ALB) — Layer 7

### What It Understands
ALB operates at the **Application Layer (Layer 7)** and understands HTTP requests. It looks at the actual application request, such as:

- URL
- Path
- Hostname
- HTTP headers
- Query strings

### Example: Microservices Architecture

Suppose you have an e-commerce application with multiple microservices:

![Path-based routing example](./images/1.png)

You can configure routing rules like:

| Incoming Request | Forward To |
|-----------------|------------|
| `/users` | User Service |
| `/products` | Product Service |
| `/orders` | Order Service |
| `/payments` | Payment Service |

ALB understands what the user is requesting and routes traffic accordingly based on the content of the HTTP request.

**Remember:** ALB = Application-level understanding (Layer 7).

### Key Features
- Content-based routing (path, hostname, headers)
- Support for HTTP/HTTPS traffic
- WebSocket support
- Request tracing
- Authentication support (Cognito, OIDC)
- Perfect for microservices and container-based applications

---

## 2. Network Load Balancer (NLB) — Layer 4

### What It Understands
NLB operates at the **Transport Layer (Layer 4)** and understands network connections. Unlike ALB, it doesn't inspect URL paths like `/users` or `/orders`.

Instead, it primarily works with:

- Source and destination IP addresses
- Port numbers
- TCP, UDP, and TLS connections

### Example: Gaming Servers

Suppose you have three game servers:

![NLB traffic distribution](./images/2.png)

When users connect to your gaming application, NLB distributes those connections across available game servers based on network-level information.

### Common Use Cases
- Online gaming servers
- IoT applications
- High-performance networking applications
- Applications requiring very low latency
- Static IP address requirements
- Extreme performance needs (millions of requests per second)

**Remember:** NLB = Network-level traffic management (Layer 4).

### Key Features
- Ultra-low latency
- Static IP addresses per Availability Zone
- Preserves source IP address
- Handles millions of requests per second
- Supports TCP, UDP, and TLS protocols

---

## 3. Gateway Load Balancer (GWLB) — Layer 3

### What It Does
GWLB is fundamentally different from ALB and NLB. It operates at the **Network Layer (Layer 3)** and its primary purpose is to deploy, scale, and manage third-party virtual network appliances, such as:

- Firewalls
- Intrusion Detection Systems (IDS)
- Intrusion Prevention Systems (IPS)
- Deep Packet Inspection (DPI) appliances

### Example: Security Inspection

Suppose a bank wants to inspect all network traffic before it reaches its application.

GWLB distributes traffic across multiple security appliances so that incoming and outgoing network traffic can be thoroughly inspected for threats.

**Remember:** GWLB = Distributes traffic across security appliances.

### Key Features
- Transparent network gateway
- Uses GENEVE encapsulation (UDP port 6081)
- Distributes traffic to third-party appliances
- Scales security infrastructure
- Maintains flow stickiness to same target appliance

### Technical Detail
GWLB uses GENEVE encapsulation protocol to transport traffic to appliances. It isn't simply a Layer 7-style packet-inspection load balancer—it's specifically designed for inserting network appliances transparently into the traffic flow.

---

## Final Comparison

| Feature | ALB | NLB | GWLB |
|---------|-----|-----|------|
| **OSI Layer** | Layer 7 | Layer 4 | Layer 3 (transparent network appliance insertion) |
| **Understands** | HTTP requests | Network connections | Network packets |
| **Routing Basis** | URL, path, hostname | IP, port, protocol | Traffic steering to appliances |
| **Main Purpose** | Application routing | High-performance networking | Security inspection |
| **Example Use** | Microservices | Gaming servers | Firewalls |
| **Latency** | Moderate | Ultra-low | Depends on appliance |
| **Static IP** | No | Yes | Yes |
| **Protocol** | HTTP/HTTPS | TCP/UDP/TLS | IP packets |

---

## Practical Implementation: Load Balancer with Target Groups

Your diagram illustrates how an AWS Elastic Load Balancer (ELB) distributes incoming traffic across multiple EC2 instances using a Target Group.

![Load Balancer Architecture with Target Groups](./images/3.png)

Let's understand the implementation flow step by step.

### Step 1: Create Multiple EC2 Instances

First, launch multiple EC2 instances (servers), each running your application.

For example:
- **EC2 Instance 1**
- **EC2 Instance 2**
- **EC2 Instance 3**

All three instances can serve the same application.

### Step 2: Create a Target Group

A **Target Group** is a collection of destinations (targets) where the load balancer forwards incoming requests.

You register your EC2 instances with this Target Group.

You can also configure **Health Checks** to ensure that traffic is sent only to healthy instances.

### Step 3: Create a Load Balancer

Create an **Application Load Balancer (ALB)** and configure a **Listener**.

The Listener receives incoming requests, for example, on **HTTP port 80**.

### Step 4: Connect Load Balancer to Target Group

Configure the ALB Listener to forward incoming requests to your Target Group.

The load balancer distributes requests across the registered healthy EC2 instances.

### Step 5: How Traffic Flows

Suppose nine users send requests:

| Requests | Destination |
|----------|-------------|
| 1, 4, 7 | EC2 Instance 1 |
| 2, 5, 8 | EC2 Instance 2 |
| 3, 6, 9 | EC2 Instance 3 |

> **Note:** This is just an illustration of distribution, not a guarantee of equal distribution. The actual distribution depends on the load balancing algorithm configured.

### Architecture Flow Summary

```
End Users
    ↓
Load Balancer (ALB)
    ↓
Listener → Forwarding Rule
    ↓
Target Group
    ↓
├── EC2 Instance 1
├── EC2 Instance 2
└── EC2 Instance 3
```

### Important AWS Concepts

- **Load Balancer**: Entry point for all incoming traffic
- **Listener**: Checks incoming connections on a configured protocol and port
- **Target Group**: Contains registered backend instances
- **Health Check**: Continuously monitors whether backend instances are healthy

### In One Line
**Users → Load Balancer → Target Group → Healthy EC2 Instances**

---

## Simple Way to Remember

### ALB — "What are you requesting?"
Routes based on URL, path, and HTTP details.

### NLB — "Where is the connection going?"
Routes based on IP, port, and protocol.

### GWLB — "Where should traffic go for inspection?"
Distributes traffic across security appliances.

---

## Learning Recommendation

**Start with ALB vs NLB first** because these are commonly encountered when deploying web applications and microservices. These two will cover most standard application needs.

**Then understand GWLB** as the specialized security-appliance solution for advanced security architectures.

---

## When to Use Each

### Use ALB When:
- Building microservices architectures
- Need content-based routing
- Working with containerized applications (ECS, EKS)
- Require authentication integration
- HTTP/HTTPS traffic is primary

### Use NLB When:
- Need extreme performance (millions of requests/sec)
- Require static IP addresses
- Ultra-low latency is critical
- Working with TCP/UDP protocols
- Gaming, IoT, or real-time applications

### Use GWLB When:
- Need to deploy third-party security appliances
- Require traffic inspection (IDS/IPS)
- Building security-first architectures
- Transparent traffic interception is needed
- Scaling firewall infrastructure
