# AWS EC2 Apache Web Server Deployment

## Project Overview
Deployed a professional static website on Amazon EC2 using Apache HTTP Server.

The website is hosted on an Amazon Linux 2023 EC2 instance and automatically configured using EC2 User Data.

## AWS Services Used
- Amazon EC2
- Security Groups
- EC2 User Data
- Apache HTTP Server
- Amazon Linux 2023

## Architecture

Internet → EC2 Public IP → Security Group → Apache Web Server → Website

## Implementation Steps

### 1. Launch EC2 Instance
- AMI: Amazon Linux 2023
- Instance Type: t2.micro / t3.micro
- Create or select a Key Pair.
- Configure Security Group.

### 2. Security Group Configuration

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

### 3. Apache Installation

Used EC2 User Data to automate Apache installation.

```bash
#!/bin/bash
dnf update -y
dnf install httpd -y
systemctl enable httpd
systemctl start httpd
```

### 4. Website Hosting

Created a custom responsive HTML and CSS website.

Website location:

`/var/www/html/index.html`

### 5. Verify Apache

```bash
sudo systemctl status httpd
```

### 6. Test Website

Open the following address in a browser:

`http://YOUR-EC2-PUBLIC-IP`

## Key Learnings

- EC2 instance deployment.
- Linux server administration.
- Apache web server installation.
- EC2 User Data automation.
- Security Group configuration.
- HTML and CSS website hosting.
- EC2 Instance Metadata (IMDSv2).

## Project Status

Successfully deployed and tested the Apache Web Server on AWS EC2.