# AWS Networking Project

## Overview

Built a simple web server infrastructure using AWS EC2, NGINX and DNS.

The goal was to connect a custom domain to an EC2 instance and serve a webpage through NGINX.

## Architecture

Domain
↓
DNS A Record
↓
EC2 Public IPv4
↓
Security Group
↓
Port 80
↓
NGINX

## What I Built

- Purchased and configured a custom domain
- Deployed an Ubuntu EC2 instance
- Configured an EC2 security group
- Allowed HTTP traffic on port 80
- Restricted SSH access to my IP
- Installed and configured NGINX
- Created a DNS A record pointing the domain to the EC2 instance
- Verified the website through the custom domain

## Key Concepts

### DNS

An A record maps a domain name to an IPv4 address.

`223mohammed.co.uk → 18.175.50.167`

### Security Groups

- TCP 22 (SSH) → My IP
- TCP 80 (HTTP) → Anywhere

### NGINX

NGINX receives HTTP requests on port 80 and serves the webpage.

## Commands Used

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo nginx -t
sudo systemctl reload nginx
dig +short 223mohammed.co.uk
curl -I http://223mohammed.co.uk
