# Secure AWS VPC Architecture with Bastion Host

## Project Overview

This project demonstrates the design and implementation of a secure AWS Virtual Private Cloud (VPC) architecture using public and private subnets. The architecture follows AWS security best practices by isolating application resources in a private subnet while providing secure administrative access through a Bastion Host.

## Architecture Diagram

```text
                    Internet
                        │
                        ▼
              Internet Gateway (IGW)
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               │
┌─────────────────┐                     │
│  Public Subnet  │                     │
│   10.0.1.0/24   │                     │
│                 │                     │
│ • Bastion Host  │                     │
│ • NAT Gateway   │                     │
└────────┬────────┘                     │
         │                              │
         ▼                              │
┌─────────────────┐                     │
│ Private Subnet  │◄────────────────────┘
│   10.0.2.0/24   │
│                 │
│ • Private EC2   │
│ • Apache Server │
└─────────────────┘
```

## Objectives

* Create a secure AWS network architecture using Amazon VPC.
* Deploy resources in public and private subnets.
* Configure Internet Gateway and NAT Gateway.
* Implement secure SSH access using a Bastion Host.
* Restrict direct internet access to private resources.
* Enable outbound internet connectivity for private instances.
* Deploy a web server in a private subnet.

## AWS Services Used

* Amazon VPC
* Amazon EC2
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups
* Network ACLs (NACLs)
* Amazon Linux 2023

## Network Configuration

### VPC

| Resource   | CIDR        |
| ---------- | ----------- |
| Secure-VPC | 10.0.0.0/16 |

### Subnets

| Subnet         | CIDR        | Type    |
| -------------- | ----------- | ------- |
| Public-Subnet  | 10.0.1.0/24 | Public  |
| Private-Subnet | 10.0.2.0/24 | Private |

## Security Implementation

### Bastion Host

* Deployed in Public Subnet
* Assigned Public IP
* SSH access restricted using Security Groups
* Acts as a jump server to access private resources

### Private Web Server

* Deployed in Private Subnet
* No Public IP assigned
* Accessible only through Bastion Host
* Protected using Security Groups

## Route Tables

### Public Route Table

| Destination | Target           |
| ----------- | ---------------- |
| 10.0.0.0/16 | Local            |
| 0.0.0.0/0   | Internet Gateway |

### Private Route Table

| Destination | Target      |
| ----------- | ----------- |
| 10.0.0.0/16 | Local       |
| 0.0.0.0/0   | NAT Gateway |

## Security Groups

### Bastion-SG

Inbound:

* SSH (22) → My IP

Outbound:

* All Traffic

### Private-Web-SG

Inbound:

* SSH (22) → Bastion-SG

Outbound:

* All Traffic

## Implementation Steps

1. Created Secure-VPC (10.0.0.0/16)
2. Created Public Subnet (10.0.1.0/24)
3. Created Private Subnet (10.0.2.0/24)
4. Attached Internet Gateway
5. Created NAT Gateway
6. Configured Route Tables
7. Configured Security Groups
8. Launched Bastion Host
9. Launched Private Web Server
10. Connected to Bastion Host using SSH
11. Connected to Private Web Server through Bastion Host
12. Installed Apache Web Server
13. Verified NAT Gateway internet access

## Validation

### SSH Access

```bash
CloudShell
    ↓
Bastion Host
    ↓
Private-Web-Server
```

### NAT Gateway Verification

```bash
curl ifconfig.me
```

Successfully returned a public IP address, confirming outbound internet access from the private subnet through the NAT Gateway.

### Apache Verification

```bash
sudo systemctl status httpd
```

Status: Active (Running)

## Learning Outcomes

* AWS VPC Design
* Subnet Segmentation
* NAT Gateway Configuration
* Internet Gateway Configuration
* Route Table Management
* Security Group Implementation
* Bastion Host Architecture
* Secure Remote Access
* EC2 Administration
* Apache Web Server Deployment

## Author

Mayank Tumbadiya

B.Tech Information Technology | AWS Cloud Practitioner
