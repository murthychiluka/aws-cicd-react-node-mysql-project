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

If one web server
