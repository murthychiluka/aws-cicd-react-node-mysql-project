# AWS Three-Tier Highly Available Architecture

## 1. Introduction

This architecture represents a highly available, multi-tier AWS web application deployed across two Availability Zones (AZs).

It uses:

- Amazon Route 53
- Bastion Hosts
- Application Load Balancers (ALBs)
- React
- Nginx
- Node.js
- PM2
- Amazon RDS
- Security Groups

The main objectives are:

1. High availability.
2. Load distribution.
3. Security.
4. Scalability.
5. Fault tolerance.

## 2. Architecture Overview

The application consists of three major tiers:

| Tier | Components | Responsibility |
|---|---|---|
| Presentation Tier | React + Nginx | Serves frontend application |
| Application Tier | Node.js + PM2 | Executes backend business logic |
| Database Tier | Amazon RDS | Stores application data |

The architecture is deployed across two Availability Zones.

- AZ-1: Primary application infrastructure.
- AZ-2: Secondary application infrastructure.

Both AZs have web and application servers. The database configuration includes a primary database and a replica.

## 3. Route 53 – DNS Service

Amazon Route 53 is AWS's DNS service.

Suppose our application URL is:

`www.mycompany.com`

When a user enters this URL:

1. Browser sends a DNS query.
2. Route 53 resolves the domain name.
3. Traffic is directed towards the Web Application Load Balancer.

Route 53 can also support health-based routing and failover configurations.

## 4. Bastion Host

A Bastion host is an EC2 instance used to securely access private EC2 instances.

Suppose web and application servers are deployed in private subnets.

Administrators cannot directly SSH into these private instances from the internet.

Instead:

1. Administrator connects to the Bastion host.
2. From the Bastion host, administrator connects to private EC2 instances.
3. Maintenance and troubleshooting activities are performed.

Example:

```bash
ssh -i mykey.pem ec2-user@<bastion-public-ip>
```

Then connect to the private instance:

```bash
ssh ec2-user@<private-ip>
```

### Why two Bastion hosts?

Having Bastion hosts in two AZs provides administrative access redundancy if one AZ becomes unavailable.

**Alternative:** AWS Systems Manager Session Manager can provide secure instance access without requiring publicly accessible Bastion hosts.

## 5. Web ALB – Web Application Load Balancer

The first Application Load Balancer distributes incoming HTTP/HTTPS traffic across multiple web servers.

ALB operates at Layer 7 of the OSI model.

### Responsibilities

- Distributes incoming requests.
- Performs health checks.
- Routes traffic to healthy web servers.
- Supports HTTPS termination.
- Improves availability.

### Example

Suppose 1,000 users access the application.

Instead of sending all requests to one web server, the Web ALB distributes requests across available web servers in both AZs.

## 6. Web Servers – React + Nginx

The architecture contains two web servers, one in each AZ.

Each web server contains:

### React

React is a JavaScript library used to build frontend user interfaces.

It provides the user-facing application.

### Nginx

Nginx is a web server that can:

- Serve React static files.
- Act as a reverse proxy.
- Forward API requests to backend services.
- Handle HTTP connections.

### Request flow

1. User accesses the application URL.
2. Web ALB forwards traffic to a healthy web server.
3. Nginx serves the React frontend.
4. React communicates with backend APIs.

### Why two web servers?

If one web server becomes unavailable, Web ALB can forward requests to the other healthy web server.

## 7. App ALB – Application Load Balancer

The second ALB distributes backend API requests across application servers.

### Responsibilities

- Receives backend API requests.
- Distributes requests across application servers.
- Performs application server health checks.
- Routes traffic only to healthy targets.

### Example

Suppose React needs customer information.

It sends an API request to the backend.

The App ALB forwards the request to a healthy Node.js application server.

## 8. Application Servers – Node.js + PM2

The architecture contains two application servers, one in each AZ.

Each application server contains:

### Node.js

Node.js is a JavaScript runtime used to execute backend application code.

Responsibilities:

- Processes API requests.
- Executes business logic.
- Communicates with databases.
- Returns responses to frontend applications.

### PM2

PM2 is a process manager for Node.js applications.

Responsibilities:

1. Starts Node.js applications.
2. Restarts applications if they crash.
3. Manages multiple application processes.
4. Collects application logs.
5. Supports application monitoring.

### Example

If a Node.js application crashes unexpectedly, PM2 can automatically restart it.

**Important:** PM2 provides application-level process management. It does not replace infrastructure-level high availability.

## 9. RDS – Database Tier

Amazon RDS is a managed relational database service.

It supports database engines such as:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server

The architecture shows:

- AZ-1: Primary RDS database.
- AZ-2: RDS Replica.

### How does it work?

1. Application servers connect to the primary database.
2. The primary database handles write operations.
3. Database changes are replicated to the replica.
4. Depending on the RDS configuration, a replica or standby can be promoted during a failure.

### Why do we need an RDS Replica?

- Improves availability when configured appropriately.
- Provides another copy of database data.
- Can help scale read operations when using a Read Replica.

### Important: Multi-AZ vs Read Replica

| Feature | Multi-AZ standby | Read Replica |
|---|---|---|
| Primary purpose | High availability | Read scaling |
| Replication | Synchronous for supported configurations | Asynchronous |
| Automatic failover | Yes, for supported configurations | Not automatic in the same way |
| Read traffic | Generally not used by applications | Can serve read traffic |

**Note:** The diagram does not specify whether the RDS Replica is a Multi-AZ standby or a Read Replica. These are different configurations.

## 10. Security Groups

Security Groups act as virtual firewalls for AWS resources.

The architecture contains six security groups.

| Security Group | Responsibility |
|---|---|
| Bastion-SG | Allows authorized administrative SSH access |
| WebALB-SG | Allows HTTPS traffic from users |
| Web-SG | Allows traffic from Web ALB |
| APPALB-SG | Allows backend API traffic from web tier |
| AppSG | Allows traffic from App ALB |
| DB-SG | Allows database traffic from application servers |

### Recommended Security Group Communication

#### 1. Bastion-SG

Allow SSH (port 22) only from authorized administrator IP addresses or use Systems Manager.

#### 2. WebALB-SG

Allow inbound HTTPS traffic on port 443 from the internet.

#### 3. Web-SG

Allow inbound application traffic only from WebALB-SG.

#### 4. APPALB-SG

Allow inbound backend API traffic from Web-SG.

#### 5. AppSG

Allow inbound application traffic only from APPALB-SG.

#### 6. DB-SG

Allow inbound database traffic only from AppSG.

Example database ports:

- MySQL: 3306
- PostgreSQL: 5432

**Best practice:** Never expose the database directly to the internet.

## 11. Complete Application Request Flow

Suppose a user accesses:

`https://www.mycompany.com`

The request follows this sequence:

1. **Route 53:** Resolves the application domain name.
2. **Web ALB:** Receives HTTPS traffic and distributes it to a healthy web server.
3. **Nginx + React:** Serves the frontend application.
4. **App ALB:** Receives backend API requests and distributes them to application servers.
5. **Node.js + PM2:** Executes backend business logic.
6. **RDS:** Stores or retrieves application data.
7. **Response:** Data returns through the backend and frontend to the user.

## 12. Why Two Availability Zones?

Availability Zones are separate locations within an AWS Region.

Deploying application components across multiple AZs helps protect against AZ-level failures.

### AZ-1

- Bastion host
- Web server
- Application server
- Primary RDS

### AZ-2

- Bastion host
- Web server
- Application server
- RDS Replica

### What happens if AZ-1 fails?

- Web ALB can route requests to AZ-2.
- App ALB can route backend requests to AZ-2.
- Database failover can happen if the database configuration supports it.

This architecture reduces the risk of a single point of failure.

## 13. Terraform Implementation

We can implement this architecture using reusable Terraform modules.

| Terraform Module | AWS Resources |
|---|---|
| network | VPC, public/private subnets, route tables |
| security | Security Groups |
| bastion | Bastion EC2 instances |
| web-alb | Web Application Load Balancer |
| web-server | Web EC2 instances and launch templates |
| app-alb | Application Load Balancer |
| app-server | Application EC2 instances |
| database | RDS and replica |

### Useful Terraform Resources

```hcl
aws_vpc
aws_subnet
aws_route_table
aws_internet_gateway
aws_nat_gateway
aws_security_group
aws_instance
aws_launch_template
aws_autoscaling_group
aws_lb
aws_lb_listener
aws_lb_target_group
aws_db_instance
```

### Useful Terraform Concepts

- `for_each`: Create multiple EC2 instances using meaningful keys.
- `count`: Create a fixed number of similar resources.
- Modules: Organize reusable infrastructure code.
- Variables: Make configurations reusable.
- Outputs: Export important resource information.
- Remote State: Store Terraform state securely in an S3 backend.

## 14. Production Architecture Improvements

For a production deployment, consider the following improvements:

1. **Auto Scaling Groups:** Automatically increase or decrease EC2 instances based on demand.
2. **Private Subnets:** Keep web and application instances private wherever possible.
3. **NAT Gateway:** Provide controlled outbound internet access to private instances.
4. **AWS Systems Manager:** Consider replacing Bastion hosts with Session Manager.
5. **ACM:** Use AWS Certificate Manager for HTTPS certificates.
6. **CloudWatch:** Monitor EC2, ALB, application and RDS metrics.
7. **AWS WAF:** Protect public-facing web traffic.
8. **RDS Backups:** Configure automated backups and test recovery.
9. **Secrets Manager:** Store database credentials securely.
10. **Route 53 Health Checks:** Configure health-based DNS routing where appropriate.

## 15. Important Interview Questions

**Q1. Why do we need two ALBs?**

The Web ALB distributes frontend traffic, while the App ALB distributes backend API traffic.

**Q2. Why do we separate web servers and application servers?**

To separate frontend and backend responsibilities, improve security, and scale each tier independently.

**Q3. Why do we need a Bastion host?**

To securely access private EC2 instances for administrative purposes.

**Q4. What happens if one AZ goes down?**

Traffic can be routed to healthy resources in the other AZ, provided the load balancers and database are configured for high availability.

**Q5. What is the difference between RDS Multi-AZ and Read Replica?**

Multi-AZ is primarily for high availability, whereas Read Replicas are primarily for read scaling.

**Q6. Why should RDS not be publicly accessible?**

To prevent direct database exposure to the internet and restrict access to authorized application servers.

**Q7. What is the role of PM2?**

PM2 manages Node.js application processes and can automatically restart crashed applications.

**Q8. How would you scale this architecture?**

Use Auto Scaling Groups for EC2 instances and appropriate scaling configurations for the database.

**Q9. How do security groups communicate?**

By referencing the security group IDs of permitted source resources instead of allowing unrestricted access.

**Q10. How would you implement this architecture using Terraform?**

Use reusable modules for networking, security, load balancers, compute and database resources.

## 16. Quick Revision

| Component | Purpose |
|---|---|
| Route 53 | DNS resolution |
| Bastion | Administrative access |
| Web ALB | Distributes frontend traffic |
| React | Frontend user interface |
| Nginx | Web server and reverse proxy |
| App ALB | Distributes backend API traffic |
| Node.js | Backend application runtime |
| PM2 | Node.js process management |
| RDS | Relational database |
| Security Groups | Network-level access control |
| Multiple AZs | High availability |

### Key Takeaway

This is a classic three-tier AWS architecture:

- Presentation Tier: React + Nginx.
- Application Tier: Node.js + PM2.
- Database Tier: Amazon RDS.

Route 53 provides DNS, ALBs distribute traffic, Bastion provides administrative access, Security Groups control network access, and multiple Availability Zones improve high availability.

**Remember:** High availability requires not just multiple EC2 instances, but also properly configured load balancers, health checks, database failover, and resilient networking.
