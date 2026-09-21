

REGION=us-east-1

VPC\_CIDR=10.0.0.0/24



SUBNET1\_CIDR=10.0.1.0/24

SUBNET3\_CIDR=10.0..0/24

SUBNET3\_CIDR="10.0.0.32/28"



AZ1="us-east-1a"

AZ2="us-east-1b"

AZ3="us-east-1c"





export AWS\_REGION=us-east-1

export VPC\_CIDR=10.0.0.0/16

export SUBNET\_CIDR=10.0.1.0/24

export PROJECT=student-nginx-lab

export VPC\_ID=vpc-0dd4f2bef2bc437cc

export SUBNET\_ID=subnet-017a5bb9016bdba8e

export IGW\_ID=igw-01faf90d25cd7df8f

export RTB\_ID=rtb-0301e9fb8d97b99a1

export ASSOCIATION\_ID=rtbassoc-0d508a049d093e157

export SG\_ID=sg-0d8d4bb7ed6a2565b

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\### 1. VPC



VPC\_ID=$(aws ec2 create-vpc \\

&#x20; --cidr-block $VPC\_CIDR \\

&#x20; --tag-specifications 'ResourceType=vpc,Tags=\[{Key=Name,Value=Vpc-name}]' \\

&#x20; --query 'Vpc.VpcId' \\

&#x20; --output text)



\### Enable DNS: DNS-SUPPORT



aws ec2 modify-vpc-attribute \\

&#x20;   --vpc-id $VPC\_ID \\

&#x20;   --enable-dns-support '{"Value":true}' \\

&#x20;   --region $REGION



\### DNS-HOSTNAME



aws ec2 modify-vpc-attribute \\

&#x20;   --vpc-id $VPC\_ID \\

&#x20;   --enable-dns-hostnames '{"Value":true}' \\

&#x20;   --region $REGION



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\### 2. Subnet



SUBNET\_ID=$(aws ec2 create-subnet \\

&#x20; --vpc-id $VPC\_ID \\

&#x20; --cidr-block $SUBNET\_CIDR \\

&#x20; --availability-zone $AZ1 \\

&#x20; --tag-specifications 'ResourceType=subnet,Tags=\[{Key=Name,Value=Frontend-Subnet}]' \\

&#x20; --query 'Subnet.SubnetId' \\

&#x20; --output text)



automatically assign public IPv4  to subnet



aws ec2 modify-subnet-attribute \\

&#x20;   --subnet-id $SUBNET1\_ID \\

&#x20;   --map-public-ip-on-launch \\

&#x20;   --region $REGION



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\### 3. Internet Gateway



IGW\_ID=$(aws ec2 create-internet-gateway \\

&#x20; --tag-specifications 'ResourceType=internet-gateway,Tags=\[{Key=Name,Value=IGW-1}]' \\

&#x20; --query 'InternetGateway.InternetGatewayId' \\

&#x20; --output text)



Then attach it to the VPC:



aws ec2 attach-internet-gateway \\

&#x20; --internet-gateway-id $IGW\_ID \\

&#x20; --vpc-id $VPC\_ID



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\### 4. Route Table



ROUTE\_TABLE\_ID=$(aws ec2 create-route-table \\

&#x20; --vpc-id $VPC\_ID \\

&#x20; --tag-specifications 'ResourceType=route-table,Tags=\[{Key=Name,Value=Frontend-RT}]' \\

&#x20; --query 'RouteTable.RouteTableId' \\

&#x20; --output text)





Add the Internet Gateway route:





aws ec2 create-route \\

&#x20; --route-table-id $ROUTE\_TABLE\_ID \\

&#x20; --destination-cidr-block 0.0.0.0/0 \\

&#x20; --gateway-id $IGW\_ID



Associate public subnet with the rout table



aws ec2 associate-route-table \\

&#x20;   --route-table-id $PUBLIC\_RT \\

&#x20;   --subnet-id $SUBNET3\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\### 5. Security Group



SG\_ID=$(aws ec2 create-security-group \\

&#x20; --group-name Frontend-SG \\

&#x20; --description "Frontend Security Group" \\

&#x20; --vpc-id $VPC\_ID \\

&#x20; --tag-specifications 'ResourceType=security-group,Tags=\[{Key=Name,Value=Frontend-SG}]' \\

&#x20; --query 'GroupId' \\

&#x20; --output text)



Allow SSH — Port 22 to SG



aws ec2 authorize-security-group-ingress \\

&#x20;   --group-id $SG\_ID \\

&#x20;   --protocol tcp \\

&#x20;   --port 22 \\

&#x20;   --cidr 0.0.0.0/0 \\

&#x20;   --region $REGION



&#x20;Allow HTTPS — Port 443

aws ec2 authorize-security-group-ingress \\

&#x20;   --group-id $SG\_ID \\

&#x20;   --protocol tcp \\

&#x20;   --port 443 \\

&#x20;   --cidr 0.0.0.0/0 \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

. Verify VPC

aws ec2 describe-vpcs \\

&#x20;   --vpc-ids $VPC\_ID \\

&#x20;   --region $REGION \\

&#x20;   --query 'Vpcs\[\*].\[VpcId,CidrBlock,State]' \\

&#x20;   --output table

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

. Verify Subnets

aws ec2 describe-subnets \\

&#x20;   --filters "Name=vpc-id,Values=$VPC\_ID" \\

&#x20;   --region $REGION \\

&#x20;   --query 'Subnets\[\*].\[SubnetId,AvailabilityZone,CidrBlock]' \\

&#x20;   --output table

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&#x20;Verify Internet Gateway

aws ec2 describe-internet-gateways \\

&#x20;   --internet-gateway-ids $IGW1\_ID $IGW2\_ID \\

&#x20;   --region $REGION \\

&#x20;   --query 'InternetGateways\[\*].\[InternetGatewayId,Attachments]' \\

&#x20;   --output json

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&#x20;Verify Route Table

aws ec2 describe-route-tables \\

&#x20;   --route-table-ids $PUBLIC\_RT\_ID \\

&#x20;   --region $REGION \\

&#x20;   --query 'RouteTables\[0].Routes' \\

&#x20;   --output table



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

DELETE

1.Delete Security Group

aws ec2 delete-security-group \\

&#x20;   --group-id $SG\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

2\. Disassociate Route Table

First find association ID:

ASSOCIATION\_ID=$(aws ec2 describe-route-tables \\

&#x20;   --route-table-ids $PUBLIC\_RT\_ID \\

&#x20;   --region $REGION \\

&#x20;   --query 'RouteTables\[0].Associations\[?SubnetId==`'$SUBNET1\_ID'`].RouteTableAssociationId' \\

&#x20;   --output text)

echo $ASSOCIATION\_ID

Then:

aws ec2 disassociate-route-table \\

&#x20;   --association-id $ASSOCIATION\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

3\. Delete Route Table

aws ec2 delete-route-table \\

&#x20;   --route-table-id $PUBLIC\_RT\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

4\. Detach IGW1

aws ec2 detach-internet-gateway \\

&#x20;   --internet-gateway-id $IGW1\_ID \\

&#x20;   --vpc-id $VPC\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

5\. Delete IGW1

aws ec2 delete-internet-gateway \\

&#x20;   --internet-gateway-id $IGW1\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

6\. Delete IGW2

IGW2 was never attached, so simply:

aws ec2 delete-internet-gateway \\

&#x20;   --internet-gateway-id $IGW2\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

7\. Delete Subnet 1

aws ec2 delete-subnet \\

&#x20;   --subnet-id $SUBNET1\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

8\. Delete Subnet 2

aws ec2 delete-subnet \\

&#x20;   --subnet-id $SUBNET2\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

9\. Delete Subnet 3

aws ec2 delete-subnet \\

&#x20;   --subnet-id $SUBNET3\_ID \\

&#x20;   --region $REGION

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

10.Delete VPC

aws ec2 delete-vpc \\

&#x20;   --vpc-id $VPC\_ID \\

&#x20;   --region $REGION



Update npm

**Since nvm isn't installed, install it:**

&#x09;curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

**Then load it:**

&#x09;source \~/.bashrc

**Check:**

&#x09;nvm --version

You should get something like:

&#x09;0.40.3

I recommend Node 22 for your project:

&#x09;nvm install 22

**Then activate it:**

&#x09;nvm use 22

Check:node -v  npm -v

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

. Frontend EC2 create koro

export FRONTEND\_INSTANCE\_ID=$(aws ec2 run-instances \\

&#x20; --image-id $AMI\_ID \\

&#x20; --instance-type t2.micro \\

&#x20; --key-name $KEY\_NAME \\

&#x20; --subnet-id $Frontend\_Subnet\_Id \\

&#x20; --security-group-ids $FRONTEND\_SG \\

&#x20; --associate-public-ip-address \\

&#x20; --user-data file://data-user.sh \\

&#x20; --tag-specifications 'ResourceType=instance,Tags=\[{Key=Name,Value=Mern-project-frontend}]' \\

&#x20; --region $AWS\_REGION \\

&#x20; --query 'Instances\[0].InstanceId' \\

&#x20; --output text)



echo $FRONTEND\_INSTANCE\_ID

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Instance status check

aws ec2 describe-instances \\

&#x20; --instance-ids $FRONTEND\_INSTANCE\_ID \\

&#x20; --region $AWS\_REGION \\

&#x20; --query 'Reservations\[0].Instances\[0].\[InstanceId,State.Name,PrivateIpAddress,PublicIpAddress]' \\

&#x20; --output table

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Public IP variable-e store koro

export FRONTEND\_PUBLIC\_IP=$(aws ec2 describe-instances \\

&#x20; --instance-ids $FRONTEND\_INSTANCE\_ID \\

&#x20; --region $AWS\_REGION \\

&#x20; --query 'Reservations\[0].Instances\[0].PublicIpAddress' \\

&#x20; --output text)



ssh -i mykey.pem ec2-user@$FRONTEND\_PUBLIC\_IP
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

touch data-user.sh

data-user.sh er modhe 


#!/bin/bash



dnf update -y



dnf install git -y



dnf install nodejs npm -y



\--------------------------

ssh -i mykey.pem ec2-user@$FRONTEND\_PUBLIC\_IP

\-------------------------

Check:



node -v

npm -v

git --version

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

10\. GitHub project clone

&#x09;git clone <YOUR\_FRONTEND\_GITHUB\_REPO\_URL>



Example:

&#x09;git clone https://github.com/yourusername/frontend.git



Then:



&#x09;cd frontend

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

11\. Dependencies install

&#x09;npm install

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

12\. .env

&#x09;nano .env

&#x09;VITE\_API\_URL=http://Backend-Public-ip:5000

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

13\. Build

&#x09;npm run build

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

14\. Nginx install

&#x09;sudo dnf install nginx -y

&#x09;sudo systemctl start nginx

&#x09;sudo systemctl enable nginx

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

15\. React build Nginx-e copy

&#x09;sudo rm -rf /usr/share/nginx/html/\*

&#x09;sudo cp -r dist/\* /usr/share/nginx/html/

&#x09;sudo systemctl restart nginx

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

16\. Browser

&#x09;http://<FRONTEND\_PUBLIC\_IP>

Example:



http://44.201.55.236

