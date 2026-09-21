Haan, এবার বুঝেছি। তোমার দেওয়া content-টাই রেখে **proper GitHub README style**-এ সাজিয়ে দিলাম। শুধু যেসব জায়গায় variable mismatch ছিল (`SUBNET1_ID`, `PUBLIC_RT`, `ROUTE_TABLE_ID` etc.), সেগুলো consistent করেছি যাতে README দেখে command বুঝতে সুবিধা হয়।

**নিচের পুরোটা `README.md`-তে paste করতে পারো।**

````markdown
# AWS VPC, EC2 & Nginx Deployment using AWS CLI

> A hands-on AWS project for creating a VPC, subnet, Internet Gateway, route table, security group, EC2 instance, and deploying a React frontend using Nginx — completely through the AWS CLI.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Prerequisites](#-prerequisites)
- [1. Configure AWS Variables](#1-configure-aws-variables)
- [2. Create VPC](#2-create-vpc)
- [3. Enable VPC DNS](#3-enable-vpc-dns)
- [4. Create Subnet](#4-create-subnet)
- [5. Create Internet Gateway](#5-create-internet-gateway)
- [6. Create Route Table](#6-create-route-table)
- [7. Create Security Group](#7-create-security-group)
- [8. Verify AWS Resources](#8-verify-aws-resources)
- [9. Install NVM & Node.js](#9-install-nvm--nodejs)
- [10. Create Frontend EC2](#10-create-frontend-ec2)
- [11. Prepare Frontend EC2](#11-prepare-frontend-ec2)
- [12. Clone GitHub Project](#12-clone-github-project)
- [13. Install Dependencies](#13-install-dependencies)
- [14. Configure Environment Variables](#14-configure-environment-variables)
- [15. Build React Application](#15-build-react-application)
- [16. Install Nginx](#16-install-nginx)
- [17. Deploy React Build using Nginx](#17-deploy-react-build-using-nginx)
- [18. Access Application](#18-access-application)
- [19. Cleanup AWS Resources](#19-cleanup-aws-resources)

---

# 🚀 Project Overview

This project demonstrates how to create and configure AWS infrastructure using the AWS CLI.

### AWS Resources Used

| Resource | Purpose |
|---|---|
| VPC | Isolated AWS network |
| Subnet | Network segment inside VPC |
| Internet Gateway | Internet connectivity |
| Route Table | Controls network traffic |
| Security Group | Controls inbound traffic |
| EC2 | Runs the application |
| Nginx | Serves the React frontend |
| Node.js | Runs frontend build tools |
| Git | Clones project from GitHub |

### Architecture

```text
                         Internet
                            |
                            |
                    Internet Gateway
                            |
                            |
                     ┌─────────────┐
                     │     VPC     │
                     │ 10.0.0.0/16 │
                     └──────┬──────┘
                            |
                     Route Table
                            |
                     Frontend Subnet
                     10.0.1.0/24
                            |
                            |
                    ┌──────────────┐
                    │  Frontend EC2│
                    │    Nginx     │
                    │ React App    │
                    └──────────────┘
````

---

# 📋 Prerequisites

Before starting, make sure you have:

* AWS Account
* AWS CLI installed
* AWS CLI configured
* Git Bash / Linux Terminal
* EC2 Key Pair
* Basic knowledge of Linux commands

Check AWS CLI:

```bash
aws --version
```

Check AWS identity:

```bash
aws sts get-caller-identity
```

---

# 1. Configure AWS Variables

Set the AWS region and network configuration.

```bash
export AWS_REGION=us-east-1

export VPC_CIDR=10.0.0.0/16

export SUBNET_CIDR=10.0.1.0/24

export AZ1=us-east-1a
export AZ2=us-east-1b
export AZ3=us-east-1c

export PROJECT=student-nginx-lab
```

> **Note:** The final configuration uses `10.0.0.0/16` as the VPC CIDR and `10.0.1.0/24` as the frontend subnet.

---

# 2. Create VPC

Create a VPC with a `Name` tag.

```bash
export VPC_ID=$(aws ec2 create-vpc \
  --cidr-block $VPC_CIDR \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=Frontend-VPC}]' \
  --region $AWS_REGION \
  --query 'Vpc.VpcId' \
  --output text)
```

Check the VPC ID:

```bash
echo $VPC_ID
```

Example:

```text
vpc-xxxxxxxxxxxxxxxxx
```

---

# 3. Enable VPC DNS

DNS support allows instances inside the VPC to resolve domain names.

## Enable DNS Support

```bash
aws ec2 modify-vpc-attribute \
  --vpc-id $VPC_ID \
  --enable-dns-support '{"Value":true}' \
  --region $AWS_REGION
```

## Enable DNS Hostnames

```bash
aws ec2 modify-vpc-attribute \
  --vpc-id $VPC_ID \
  --enable-dns-hostnames '{"Value":true}' \
  --region $AWS_REGION
```

---

# 4. Create Subnet

Create the frontend subnet inside the VPC.

```bash
export SUBNET_ID=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block $SUBNET_CIDR \
  --availability-zone $AZ1 \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Frontend-Subnet}]' \
  --region $AWS_REGION \
  --query 'Subnet.SubnetId' \
  --output text)
```

Check the subnet ID:

```bash
echo $SUBNET_ID
```

## Automatically Assign Public IPv4

Enable automatic public IPv4 assignment for instances launched in this subnet.

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id $SUBNET_ID \
  --map-public-ip-on-launch \
  --region $AWS_REGION
```

---

# 5. Create Internet Gateway

Create an Internet Gateway.

```bash
export IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=Frontend-IGW}]' \
  --region $AWS_REGION \
  --query 'InternetGateway.InternetGatewayId' \
  --output text)
```

Check the ID:

```bash
echo $IGW_ID
```

## Attach Internet Gateway to VPC

```bash
aws ec2 attach-internet-gateway \
  --internet-gateway-id $IGW_ID \
  --vpc-id $VPC_ID \
  --region $AWS_REGION
```

---

# 6. Create Route Table

Create a route table for the public subnet.

```bash
export ROUTE_TABLE_ID=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Frontend-RT}]' \
  --region $AWS_REGION \
  --query 'RouteTable.RouteTableId' \
  --output text)
```

Check:

```bash
echo $ROUTE_TABLE_ID
```

## Add Internet Gateway Route

Create a default route to the Internet Gateway.

```bash
aws ec2 create-route \
  --route-table-id $ROUTE_TABLE_ID \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID \
  --region $AWS_REGION
```

## Associate Route Table with Subnet

```bash
export ASSOCIATION_ID=$(aws ec2 associate-route-table \
  --route-table-id $ROUTE_TABLE_ID \
  --subnet-id $SUBNET_ID \
  --region $AWS_REGION \
  --query 'AssociationId' \
  --output text)
```

Check:

```bash
echo $ASSOCIATION_ID
```

---

# 7. Create Security Group

Create a security group for the frontend EC2.

```bash
export SG_ID=$(aws ec2 create-security-group \
  --group-name Frontend-SG \
  --description "Frontend Security Group" \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=Frontend-SG}]' \
  --region $AWS_REGION \
  --query 'GroupId' \
  --output text)
```

Check:

```bash
echo $SG_ID
```

---

## 🔐 Allow SSH — Port 22

```bash
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0 \
  --region $AWS_REGION
```

> **Security Note:** For production, replace `0.0.0.0/0` with your own public IP.

---

## 🌐 Allow HTTP — Port 80

Nginx will serve the React application over HTTP.

```bash
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0 \
  --region $AWS_REGION
```

---

## 🔒 Allow HTTPS — Port 443

```bash
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0 \
  --region $AWS_REGION
```

---

# 8. Verify AWS Resources

## Verify VPC

```bash
aws ec2 describe-vpcs \
  --vpc-ids $VPC_ID \
  --region $AWS_REGION \
  --query 'Vpcs[*].[VpcId,CidrBlock,State]' \
  --output table
```

---

## Verify Subnet

```bash
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --region $AWS_REGION \
  --query 'Subnets[*].[SubnetId,AvailabilityZone,CidrBlock,MapPublicIpOnLaunch]' \
  --output table
```

---

## Verify Internet Gateway

```bash
aws ec2 describe-internet-gateways \
  --internet-gateway-ids $IGW_ID \
  --region $AWS_REGION \
  --query 'InternetGateways[*].[InternetGatewayId,Attachments]' \
  --output json
```

---

## Verify Route Table

```bash
aws ec2 describe-route-tables \
  --route-table-ids $ROUTE_TABLE_ID \
  --region $AWS_REGION \
  --query 'RouteTables[0].Routes' \
  --output table
```

---

# 9. Install NVM & Node.js

If NVM is not already installed, install it using the official installation script.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Load NVM:

```bash
source ~/.bashrc
```

Check NVM:

```bash
nvm --version
```

Expected:

```text
0.40.3
```

---

## Install Node.js 22

```bash
nvm install 22
```

Activate Node.js 22:

```bash
nvm use 22
```

Verify:

```bash
node -v
npm -v
```

---

# 10. Create Frontend EC2

> Run this command from your local machine / Git Bash where AWS CLI is configured.

Make sure these variables are available:

```bash
echo $AWS_REGION
echo $VPC_ID
echo $SUBNET_ID
echo $SG_ID
```

Set your AMI ID and key pair:

```bash
export AMI_ID=<YOUR_AMI_ID>
export KEY_NAME=<YOUR_KEY_PAIR_NAME>
```

Create the EC2 instance:

```bash
export FRONTEND_INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name $KEY_NAME \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --associate-public-ip-address \
  --user-data file://data-user.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Mern-project-frontend}]' \
  --region $AWS_REGION \
  --query 'Instances[0].InstanceId' \
  --output text)
```

Check:

```bash
echo $FRONTEND_INSTANCE_ID
```

---

# 11. Prepare Frontend EC2

## Check Instance Status

```bash
aws ec2 describe-instances \
  --instance-ids $FRONTEND_INSTANCE_ID \
  --region $AWS_REGION \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,PrivateIpAddress,PublicIpAddress]' \
  --output table
```

---

## Store Public IP

```bash
export FRONTEND_PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids $FRONTEND_INSTANCE_ID \
  --region $AWS_REGION \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)
```

Check:

```bash
echo $FRONTEND_PUBLIC_IP
```

---

## Connect to EC2

```bash
ssh -i mykey.pem ec2-user@$FRONTEND_PUBLIC_IP
```

> Replace `mykey.pem` with the path/name of your EC2 key pair.

---

# 12. Configure EC2 using User Data

Create the user-data script on your local machine:

```bash
touch data-user.sh
```

Add the following:

```bash
#!/bin/bash

dnf update -y

dnf install git -y

dnf install nodejs npm -y

dnf install nginx -y

systemctl start nginx

systemctl enable nginx
```

The script automatically installs:

* Git
* Node.js
* npm
* Nginx

when the EC2 instance starts.

---

# 13. Check Installed Software

After connecting to the EC2 instance:

```bash
node -v
```

```bash
npm -v
```

```bash
git --version
```

```bash
nginx -v
```

---

# 14. Clone GitHub Project

Clone your frontend project:

```bash
git clone <YOUR_FRONTEND_GITHUB_REPO_URL>
```

Example:

```bash
git clone https://github.com/yourusername/frontend.git
```

Enter the project directory:

```bash
cd frontend
```

Check the project:

```bash
ls
```

Expected structure may look like:

```text
frontend/
├── public/
├── src/
├── package.json
├── package-lock.json
├── vite.config.js
└── index.html
```

---

# 15. Install Dependencies

Run inside the frontend project directory:

```bash
npm install
```

This installs all dependencies listed in `package.json`.

---

# 16. Configure Environment Variables

Create the `.env` file:

```bash
nano .env
```

Add:

```env
VITE_API_URL=http://<BACKEND_PUBLIC_IP>:5000
```

Example:

```env
VITE_API_URL=http://18.207.195.28:5000
```

Save the file.

> **Important:** Do not commit `.env` if it contains private credentials or secrets.

---

# 17. Build React Application

Run:

```bash
npm run build
```

For a Vite React project, this creates a `dist` directory.

Check:

```bash
ls
```

Expected:

```text
dist
node_modules
public
src
package.json
package-lock.json
vite.config.js
```

---

# 18. Install Nginx

If Nginx was not installed through `data-user.sh`, install it manually:

```bash
sudo dnf install nginx -y
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable Nginx on system boot:

```bash
sudo systemctl enable nginx
```

Check status:

```bash
sudo systemctl status nginx
```

---

# 19. Deploy React Build using Nginx

Remove the default Nginx files:

```bash
sudo rm -rf /usr/share/nginx/html/*
```

Copy the React build:

```bash
sudo cp -r dist/* /usr/share/nginx/html/
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Check Nginx:

```bash
sudo systemctl status nginx
```

---

# 20. Access Application

Open the following URL in your browser:

```text
http://<FRONTEND_PUBLIC_IP>
```

Example:

```text
http://44.201.55.236
```

Your React application should now be served by Nginx.

---

# 🧹 21. Cleanup AWS Resources

> ⚠️ Run the cleanup commands only when you are sure that you no longer need the resources.

---

## 21.1 Terminate EC2 Instance

```bash
aws ec2 terminate-instances \
  --instance-ids $FRONTEND_INSTANCE_ID \
  --region $AWS_REGION
```

Wait until the instance is terminated before deleting dependent resources.

---

## 21.2 Delete Security Group

```bash
aws ec2 delete-security-group \
  --group-id $SG_ID \
  --region $AWS_REGION
```

---

## 21.3 Find Route Table Association ID

```bash
export ASSOCIATION_ID=$(aws ec2 describe-route-tables \
  --route-table-ids $ROUTE_TABLE_ID \
  --region $AWS_REGION \
  --query 'RouteTables[0].Associations[?SubnetId==`'$SUBNET_ID'`].RouteTableAssociationId' \
  --output text)
```

Check:

```bash
echo $ASSOCIATION_ID
```

---

## 21.4 Disassociate Route Table

```bash
aws ec2 disassociate-route-table \
  --association-id $ASSOCIATION_ID \
  --region $AWS_REGION
```

---

## 21.5 Delete Route Table

```bash
aws ec2 delete-route-table \
  --route-table-id $ROUTE_TABLE_ID \
  --region $AWS_REGION
```

---

## 21.6 Detach Internet Gateway

```bash
aws ec2 detach-internet-gateway \
  --internet-gateway-id $IGW_ID \
  --vpc-id $VPC_ID \
  --region $AWS_REGION
```

---

## 21.7 Delete Internet Gateway

```bash
aws ec2 delete-internet-gateway \
  --internet-gateway-id $IGW_ID \
  --region $AWS_REGION
```

---

## 21.8 Delete Subnet

```bash
aws ec2 delete-subnet \
  --subnet-id $SUBNET_ID \
  --region $AWS_REGION
```

---

## 21.9 Delete VPC

```bash
aws ec2 delete-vpc \
  --vpc-id $VPC_ID \
  --region $AWS_REGION
```

---

# ✅ Final Result

After completing the steps above:

```text
AWS VPC
   │
   ├── Internet Gateway
   │
   ├── Route Table
   │
   └── Frontend Subnet
          │
          └── EC2 Instance
                 │
                 ├── Node.js
                 ├── Git
                 └── Nginx
                       │
                       └── React Frontend
```

The React frontend is hosted on an AWS EC2 instance and served through Nginx.

---

# ⚠️ Important Notes

### 1. Never commit secrets

Do not put MongoDB passwords, API keys, private keys, or `.env` secrets into GitHub.

### 2. SSH Security

For learning purposes:

```text
0.0.0.0/0
```

is used above.

For production, restrict SSH access to your own IP address.

### 3. AWS Costs

EC2, Elastic IP, NAT Gateway, and other AWS resources may incur charges depending on your AWS account and usage.

Always clean up resources after completing the lab.

---

## 👨‍💻 Author

**Ratul Sarkar**

B.Tech CSE

---

⭐ If this project helped you understand AWS CLI, VPC, EC2 and Nginx deployment, consider giving the repository a star.

````

### একটা গুরুত্বপূর্ণ correction করেছি

তোমার original notes-এ এই ধরনের mismatch ছিল:

```bash
--route-table-id $PUBLIC_RT
--subnet-id $SUBNET3_ID
````

কিন্তু আগে তুমি তৈরি করেছিলে:

```bash
ROUTE_TABLE_ID
SUBNET_ID
```

তাই README-তে আমি **একটাই consistent naming** রেখেছি:

```bash
$VPC_ID
$SUBNET_ID
$IGW_ID
$ROUTE_TABLE_ID
$ASSOCIATION_ID
$SG_ID
$FRONTEND_INSTANCE_ID
$FRONTEND_PUBLIC_IP
```

এতে GitHub README দেখে পরে command চালানোর সময় confusion হবে না।
