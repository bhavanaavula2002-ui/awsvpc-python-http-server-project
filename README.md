# AWS VPC Python HTTP Server Project

## Project Overview

This project demonstrates deployment of a Python HTTP Server application on AWS using custom networking infrastructure.

The project includes:

* Custom VPC
* Public and Private Subnets
* Internet Gateway
* Route Tables
* Security Groups
* EC2 Ubuntu Server
* Application Load Balancer
* Python HTTP Server running on Port 8000
* GitHub Version Control

The Application Load Balancer receives traffic on Port 80 and forwards it to the EC2 instance running the Python HTTP server on Port 8000.

---

# Project Architecture

```text
Internet
   ↓
Application Load Balancer (Port 80)
   ↓
EC2 Ubuntu Server
   ↓
Python HTTP Server (Port 8000)
```

---



# AWS Services Used

| Service                   | Purpose                |
| ------------------------- | ---------------------- |
| AWS VPC                   | Custom private network |
| Subnets                   | Network segmentation   |
| Internet Gateway          | Internet connectivity  |
| Route Tables              | Traffic routing        |
| Security Groups           | Firewall configuration |
| EC2                       | Virtual server hosting |
| Application Load Balancer | Traffic distribution   |
| Python HTTP Server        | Website hosting        |
| GitHub                    | Version control        |

---

# VPC Configuration

| Component        | Configuration |
| ---------------- | ------------- |
| VPC Name         | my-vpc        |
| VPC CIDR         | 10.0.0.0/16   |
| Public Subnet    | 10.0.0.0/20   |
| Public Subnet 2  | 10.0.16.0/20  |
| Private Subnet   | 10.0.128.0/20 |
| Private Subnet 2 | 10.0.144.0/20 |

---

# Security Group Configuration

| Rule Type  | Port | Source    |
| ---------- | ---- | --------- |
| SSH        | 22   | My IP     |
| HTTP       | 80   | 0.0.0.0/0 |
| Custom TCP | 8000 | 0.0.0.0/0 |

---

# EC2 Configuration

| Component        | Value          |
| ---------------- | -------------- |
| Operating System | Ubuntu         |
| Instance Type    | t2.micro       |
| Server Name      | python-server  |
| Security Group   | python-http-sg |

---

# Application Load Balancer Configuration

| Component         | Value           |
| ----------------- | --------------- |
| Type              | Internet-facing |
| Listener          | HTTP : 80       |
| Target Group Port | 8000            |
| Target Type       | Instance        |

---

# Python HTTP Server

The website is hosted using Python’s built-in HTTP server.

Command used:

```bash
python3 -m http.server 8000
```

---

# Website Code

## index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>AWS VPC DevOps Project</title>
</head>
<body>
    <h1>AWS VPC Project Running Successfully</h1>
    
</body>
</html>
```

---

# Steps Performed

## 1. Created Custom VPC

* Created VPC with CIDR block 10.0.0.0/16
* Configured public and private subnets

---

## 2. Configured Internet Connectivity

* Created Internet Gateway
* Attached Internet Gateway to VPC
* Configured Route Tables

---

## 3. Configured Security

* Created Security Group
* Opened ports:

  * 22 for SSH
  * 80 for HTTP
  * 8000 for Python server

---

## 4. Launched EC2 Instance

* Ubuntu EC2 instance created
* Attached to public subnet
* Assigned public IP

---

## 5. Installed Python

Commands used:

bash
sudo apt update
sudo apt install python3 -y
```

---

## 6. Created Website

Created index.html file inside EC2 server.

---

## 7. Started Python HTTP Server

```bash
python3 -m http.server 8000
```

---

## 8. Created Target Group

* Protocol: HTTP
* Port: 8000
* Registered EC2 instance

---

## 9. Created Application Load Balancer

* Listener configured on Port 80
* Forwarded traffic to Target Group on Port 8000

---

# Traffic Flow

```text
Client Browser
      ↓
Load Balancer : Port 80
      ↓
EC2 Instance : Port 8000
      ↓
Python HTTP Server
```

# Git Commands Used

```bash
git init
git add .
git commit -m "Initial AWS project commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/aws-python-http-server-project.git
git push -u origin main
```

---

# Key Concepts Learned

* AWS Networking
* VPC Architecture
* Public and Private Subnets
* Security Groups
* EC2 Deployment
* Load Balancer Configuration
* Port Forwarding
* Python HTTP Server
* Linux Commands
* Git and GitHub

---

# Challenges Faced

* CIDR overlap issue while creating subnets
* Understanding public vs private subnets
* Configuring Security Group rules
* Allowing inbound traffic on Port 8000
* Connecting Application Load Balancer to EC2 instance

---

# Future Improvements

* Docker Containerization
* Terraform Automation
* CI/CD Pipeline
* HTTPS Configuration
* Auto Scaling
* CloudWatch Monitoring

---

---

# Repository Structure

```text
aws-python-http-server-project/
│
├── index.html
├── README.md
├── architecture.png
└── screenshots/
    ├── vpc.png
    ├── subnets.png
    ├── security-group.png
    ├── ec2-instance.png
    ├── load-balancer.png
    └── website-output.png
```
