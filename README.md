# scalable-web-application-on-AWS

In this runbook, we will implement the PHP Mailing deployment with multi-tier architecture on AWS. We will be using the Amazon EC2 service on AWS for Webservers and Appservers. For the Mysql database, we will use the RDS service. We'll also see how to connect the Webserver to the Appservers and the Appservers with the Database to achieve a multi-tier application architecture deployment.

STEP 1: Create The Base Networking Infrastructure For NAT/ELB, Webservers, Appservers and Database
A) Create The VPC Network
Name: Prod-VPC
CidirBlock: 10.0.0.0/16

B) Create The NAT/AL Subnet 1 and 2
NAT/ALB Subnet 1
Name: Prod-NAT-ALB-Subnet-1
CidirBlock: 10.0.5.0/28
Availability Zone: us-west-1a
NAT/ALB Subnet 2
Name: Prod-NAT-ALB-Subnet-2
CidirBlock: 10.0.10.0/28
Availability Zone: us-west-1c

B) Create The Webserver Subnet 1 and 2
Webserver Subnet 1
Name: Prod-Webserver-Subnet-1
CidirBlock: 10.0.15.0
Availability Zone: us-west-1a
Webserver Subnet 2
Name: Prod-Webserver-Subnet-2
CidirBlock: 10.0.20.0
Availability Zone: us-west-1c

C) Create The Appserver Subnet 1 and 2
Appserver Subnet 1
Name: Prod-Appserver-Subnet-1
CidirBlock: 10.0.25.0
Availability Zone: us-west-1a
Appserver Subnet 2
Name: Prod-Appserver-Subnet-2
CidirBlock: 10.0.30.0
Availability Zone: us-west-1c

D) Create The Database Subnet 1 and 2
Database Subnet 1
Name: Prod-db-Subnet-1
CidirBlock: 10.0.35.0
Availability Zone: us-west-1a
Database Subnet 2
Name: Prod-db-Subnet-2
CidirBlock: 10.0.40.0
Availability Zone: us-west-1c
STEP 2: Create 4 Public Route Rable and 4 Private Route Tables (Because of NAT Redundancy Implementation)
See AWS Doc: https://www.shorturl.at/HSU18

A) NAT/ALB Public Subnet 1 Route Table
Name: Prod-NAT-ALB-Public-RT-1
VPC: Select the Prod-VPC

B) NAT/ALB Public Subnet 2 Route Table
Name: Prod-NAT-ALB-Public-RT-2
VPC: Select the Prod-VPC

C) Webserver Subnet 1 Route Table
Name: Prod-Webserver-RT-1
VPC: Select the Prod-VPC

D) Webserver Subnet 2 Route Table
Name: Prod-Webserver-RT-2
VPC: Select the Prod-VPC

E) Appserver Subnet 1 Table Table
Name: Prod-Appserver-RT-1
VPC: Select the Prod-VPC

F) Appserver Subnet 2 Table Table
Name: Prod-Appserver-RT-2
VPC: Select the Prod-VPC

G) Database Subnet 1 Route Table
Name: Prod-Database-RT-1
VPC: Select the Prod-VPC

H) Database Subnet 2 Route Table
Name: Prod-Database-RT-2
VPC: Select the Prod-VPC

STEP 3: Associate All Above Route Tables With Their Respective Subnets
Associate Prod-NAT-ALB-Public-RT-1 with Prod-NAT-ALB-Subnet-1
Associate Prod-NAT-ALB-Public-RT-2 with Prod-NAT-ALB-Subnet-2
Associate Prod-Webserver-RT-1 with Prod-Webserver-Subnet-1
Associate Prod-Webserver-RT-2 with Prod-Webserver-Subnet-2
Associate Prod-Appserver-RT-1 with Prod-Appserver-Subnet-1
Associate Prod-Appserver-RT-2 with Prod-Appserver-Subnet-2
Associate Prod-Database-RT-1 with Prod-db-Subnet-1
Associate Prod-Database-RT-2 with Prod-db-Subnet-2

STEP 4: Create and Configure IGW and NAT Gateways
A) Create and Configure IGW to Expose The NAT/ALB Subnet 1 and NAT/ALB Subnet 2
Create the Internet Gatway
Name: Prod-VPC-IGW
VPC: Select the Prod-VPC Network
Configure/Edit the Prod-NAT-ALB-Public-RT-1 Route Table
Destination: 0.0.0.0/0
Target: Select the Prod-VPC-IGW
SAVE
Configure/Edit the Prod-NAT-ALB-Public-RT-2 Route Table
Destination: 0.0.0.0/0
Target: Select the Prod-VPC-IGW
SAVE
Configure/Edit the Prod-Webserver-RT-1 Route Table
Destination: 0.0.0.0/0
Target: Select the Prod-VPC-IGW
SAVE
Configure/Edit the Prod-Webserver-RT-2 Route Table
Destination: 0.0.0.0/0
Target: Select the Prod-VPC-IGW
SAVE

B) Create and Configure The NAT Gateways to point at the App and Database Tiers/Subnets
Create the First NAT Gateway
Name: Prod-NAT-Gateway-1
Subnet: Select Prod-NAT-ALB-Subnet-1
Elastic IP: Clcik Allocate Elastic IP
Click Create NAT gateway
Create the Second NAT Gateway
Name: Prod-NAT-Gateway-2
Subnet: Select Prod-NAT-ALB-Subnet-2
Elastic IP: Clcik Allocate Elastic IP
Click Create NAT gateway

C) Configure/Edit the Route Tables of Appserver subnets and Database subnets to Add the Nat gateway Configs
C.1) Update the Appserver subnet Route tables (1 and 2) with the following configs
Select the Prod-Appserver-RT-1
Click on Edit and Add route
Destination: 0.0.0.0/0
Target: Select Prod-NAT-Gateway-1

Select the Prod-Appserver-RT-2
Click on Edit and Add route
Destination: 0.0.0.0/0
Target: Select Prod-NAT-Gateway-2

C.2) Update the Database subnet Route tables (1 and 2) with the following configs
Select the Prod-Database-RT-1
Click on Edit and Add route
Destination: 0.0.0.0/0
Target: Select Prod-NAT-Gateway-1
Select the Prod-Database-RT-2
Click on Edit and Add route
Destination: 0.0.0.0/0

Target: Select Prod-NAT-Gateway-2
STEP 5: Create Security Groups
Create the Bastion Host Security Group
Click on Create Security group
Name: Bastion-Host-Security-Group
Inbound:
Ports: 22
Source: Provide Your IP or 0.0.0.0/0
Create the Frontend/External Load Balancer Security Group
Navigate to Security groups
Click on Create Security group
Name: Frontend-LB-Security-Group

Inbound:

Ports: 80 and 443
Source: 0.0.0.0/0
Click Create Security Group

Create the Webservers Security Group
Click on Create Security group
Name: Webservers-Security-Group
Inbound:
Ports: 80 and 443
Source: Provide the Frontend-LB-Security-Group ID
Ports: 22
Source: Bastion-Host-Security-Group ID
Create the Backend Load Balancer Security Group
Click on Create Security group
Name: Backend-LB-Security-Group

Inbound:
Ports: 80 and 443
Source: Provide the Webservers-Security-Group ID
Create the Appservers Security Group
Click on Create Security group
Name: Appservers-Security-Group

Inbound:
Ports: 80 and 443
Source: Provide the Backend-LB-Security-Group ID
Ports: 22
Source: Bastion-Host-Security-Group ID
Create the Database Security Group
Click on Create Security group
Name: Database-Security-Group

Inbound:
Ports: 3306
Source: Provide the Appservers-Security-Group ID
Ports: 3306
Source: Bastion-Host-Security-Group ID
STEP 6: Create Frontend and Backend Load Balancers
Create Frontend Load Balancer
Listeners and routing:

Click on Create a target group to create HTTP target group
target type: select instances
Target group name: Frontend-LB-HTTP-TG
Protocol and Port: HTTP:80
VPC: Select Prod-VPC
Protocol version: HTTP1
Health checks: HTTP
Health check path: /VenturaMailingApp.php
Click on Next
Click on Create target group
Navigate to EC2/Load Balancers and Click on Create Load Balancer

Type: Choose Application Load Balancer

Load balancer name: Prod-Frontend-LB

Scheme: Internet-facing

IP address type: IPv4

Network mapping:

VPC: Select Prod-VPC
Mappings: Select the Prod-NAT-ALB-Subnet-1 and Prod-NAT-ALB-Subnet-2 frontend subnets
Security groups: Select the Frontend-LB-Security-Group

Listeners and routing:

Protocol: HTTP
Listener HTTP:80
Select the Frontend-LB-HTTP-TG
Click on Create load balancer

Create Backend Load Balancer
Listeners and routing:

Click on Create a target group to create HTTP target group
target type: select instances
Target group name: Backend-LB-HTTP-TG
Protocol and Port: HTTP:80
VPC: Select Prod-VPC
Protocol version: HTTP1
Health checks: HTTP
Health check path: /VenturaMailingApp.php
Click on Next
Click on Create target group
Navigate to EC2/Load Balancers and Click on Create Load Balancer

Type: Choose Application Load Balancer

Load balancer name: Prod-Backend-LB

Scheme: Internet-facing

IP address type: IPv4

Network mapping:

VPC: Select Prod-VPC
Mappings: Select the Prod-Webserver-Subnet-1 and Prod-Webserver-Subnet-2 Webserver/Provate subnets
Security groups: Select the Backend-LB-Security-Group

Listeners and routing:

Protocol: HTTP
Listener HTTP:80
Select the Backend-LB-HTTP-TG
Click on Create load balancer

STEP 7: Create a Database Subnet Group and Database Instance (RDS)
A) Create Databse Subnet Group
Navigate to the RDS Service
Click on Subnet groups
Click Create DB Subnet Group
Name: prod-db-subnet-group
VPC: Select Prod-VPC
Availability Zones: Select the two zones you used for this project. Example us-west-1a and us-west-1c
Subnets: Select Prod-db-Subnet-1 and Prod-db-Subnet-2
Click on CREATE

B) Create a Database Instance
Navigate to the RDS Service
Click on Databases and Create Database
Choose a database creation method: Select Standard create

Engine type: MySQL

Engine Version: Select the latest

Templates: Production
