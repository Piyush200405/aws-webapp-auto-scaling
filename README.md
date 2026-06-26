# Web Application Hosting with Auto Scaling on AWS

## Project Overview

This project demonstrates a highly available and scalable web application deployment using AWS services.

## AWS Services Used

- Amazon EC2
- Application Load Balancer (ALB)
- Auto Scaling Group
- Amazon CloudWatch
- Amazon VPC
- Internet Gateway
- Security Groups
- Amazon Machine Image (AMI)
- Launch Template

## Features

- Automated scaling based on CPU utilization
- Application Load Balancer
- Health checks
- Automatic instance replacement
- High availability
- Zero downtime deployment
- CloudWatch monitoring

## Architecture

![Architecture](architecture.png)

## Project Workflow

1. Create VPC
2. Create Public Subnets
3. Configure Internet Gateway
4. Configure Route Tables
5. Create Security Groups
6. Launch EC2 Instance
7. Install Apache Web Server
8. Create AMI
9. Create Launch Template
10. Create Target Group
11. Create Application Load Balancer
12. Create Auto Scaling Group
13. Configure CloudWatch Scaling Policy
14. Test Scale-Out
15. Test Scale-In

## Outcome

- Automatic Scale-Out
- Automatic Scale-In
- Load Balanced Application
- Zero Downtime
- High Availability