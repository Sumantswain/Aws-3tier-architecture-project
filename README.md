# 🚀 AWS 3-Tier Web Architecture Project
<img width="2558" height="1524" alt="Screenshot 2026-03-12 191004" src="https://github.com/user-attachments/assets/d7e4716d-1211-4481-8144-03b473ef7396" />
<img width="2554" height="1519" alt="Screenshot 2026-03-12 190802" src="https://github.com/user-attachments/assets/5c32e0b1-6ef6-4abf-8145-39d0a6becb9e" />



## 📌 Overview
This project demonstrates the deployment of a scalable, highly available, and fault-tolerant 3-tier web architecture on Amazon Web Services (AWS). The architecture separates the application into three layers: Web Tier, Application Tier, and Database Tier.

This project is based on AWS workshop implementation and enhanced with practical cloud engineering concepts.

---

## 🏗️ Architecture Overview

The system is designed using a multi-tier architecture:

- **Web Tier (Presentation Layer):**
  - Hosted on EC2 instances running Nginx
  - Serves React.js frontend
  - Connected to public Application Load Balancer

- **Application Tier (Logic Layer):**
  - Node.js backend application
  - Hosted on EC2 instances
  - Connected via internal load balancer

- **Database Tier (Data Layer):**
  - Amazon Aurora MySQL (Multi-AZ)
  - Ensures high availability and reliability

👉 This architecture ensures scalability, fault tolerance, and separation of concerns :contentReference[oaicite:0]{index=0}

---

## ☁️ AWS Services Used

- Amazon EC2
- Amazon VPC (Public & Private Subnets)
- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Amazon RDS / Aurora MySQL
- IAM (Identity & Access Management)
- Security Groups
- Internet Gateway & NAT Gateway
- AWS S3 (for assets)

---

## 🌐 Network Architecture

- Custom VPC created
- Public Subnets → Web Tier (ALB + EC2)
- Private Subnets → App Tier + Database
- Internet Gateway for public access
- NAT Gateway for private resources

---

## ⚙️ Features Implemented

- High Availability using Multi-AZ deployment
- Load Balancing using ALB
- Auto Scaling for EC2 instances
- Secure architecture using private subnets
- Database redundancy using Aurora Multi-AZ

---

## 🚀 Deployment Steps

1. Created VPC and configured subnets (public & private)
2. Setup Internet Gateway and NAT Gateway
3. Configured Security Groups
4. Launched EC2 instances for Web & App tiers
5. Configured Application Load Balancer
6. Setup Auto Scaling Groups
7. Created Aurora MySQL database
8. Connected application to database
9. Deployed React + Node.js application

---

## 📸 Screenshots
 
- VPC Setup
- <img width="2557" height="1522" alt="Screenshot 2026-03-12 191458" src="https://github.com/user-attachments/assets/3081da6b-4dbf-4cde-bbe7-bb5ab0564269" />
- <img width="2559" height="1529" alt="Screenshot 2026-03-12 191521" src="https://github.com/user-attachments/assets/cc2074d9-b1e2-4b65-9102-7a417cdd7880" />
- Subnets
- <img width="2555" height="1525" alt="Screenshot 2026-03-12 191721" src="https://github.com/user-attachments/assets/63421622-d4a6-449c-a924-52b218b172fb" />
- Route Table
- <img width="2559" height="1522" alt="Screenshot 2026-03-12 191735" src="https://github.com/user-attachments/assets/54e8b3db-b39d-42f9-88dc-75ae5636a2dd" />
- Internet gateway
- <img width="2558" height="1519" alt="Screenshot 2026-03-12 191804" src="https://github.com/user-attachments/assets/ec20878c-9f17-49e5-9ca0-d824d81edf80" />
- NAT gateway
- <img width="2558" height="1533" alt="Screenshot 2026-03-12 191839" src="https://github.com/user-attachments/assets/f8eb815b-4005-44a0-b6ee-2eb942a4df22" />
- Security Group
- <img width="2558" height="1526" alt="Screenshot 2026-03-12 191918" src="https://github.com/user-attachments/assets/0227b8d5-b328-4f24-902a-adef781db304" />
- EC2 Instances
- <img width="2547" height="1524" alt="Screenshot 2026-03-12 192525" src="https://github.com/user-attachments/assets/e388b902-2348-496f-acfc-1f24ed572de2" />
- Load Balancer & target Groups
- <img width="2559" height="1528" alt="Screenshot 2026-03-12 192400" src="https://github.com/user-attachments/assets/ffbd077f-740a-428e-9711-430e4b5c73b7" />
- <img width="2557" height="1527" alt="Screenshot 2026-03-12 192427" src="https://github.com/user-attachments/assets/710e3a4c-0eae-4b0f-a0cb-a5feb4e252d7" />
- Auto Scaling
- <img width="2557" height="1528" alt="Screenshot 2026-03-12 192340" src="https://github.com/user-attachments/assets/daf9ea3e-91f3-44aa-8a47-3b56da74d57a" />
- <img width="2551" height="1522" alt="Screenshot 2026-03-12 192552" src="https://github.com/user-attachments/assets/023802ac-9970-4af9-832d-87a3f84fba0e" />
- RDS / Aurora
- <img width="2555" height="1529" alt="Screenshot 2026-03-12 192035" src="https://github.com/user-attachments/assets/39317307-72e5-4e76-8319-5553d4e224c4" />
- <img width="2552" height="1527" alt="Screenshot 2026-03-12 192051" src="https://github.com/user-attachments/assets/735b0842-ed47-4f22-9d53-c608dacffb74" />
- <img width="2551" height="1516" alt="Screenshot 2026-03-12 193331" src="https://github.com/user-attachments/assets/38539d78-4cbd-42b2-beea-1ef6eeb51ce1" />
- S3
- <img width="2559" height="1526" alt="Screenshot 2026-03-12 192238" src="https://github.com/user-attachments/assets/b4939fc9-f3b0-4897-b10c-c1e7193531b8" />
- <img width="2554" height="1512" alt="Screenshot 2026-03-12 192251" src="https://github.com/user-attachments/assets/d2cf9c2a-e98f-428d-9d13-2c3678327034" />

- Final Application Output  
- <img width="2558" height="1524" alt="Screenshot 2026-03-12 191004" src="https://github.com/user-attachments/assets/e6a1928f-76b1-4fa1-b93c-91634b742bbb" />
- <img width="2554" height="1519" alt="Screenshot 2026-03-12 190802" src="https://github.com/user-attachments/assets/c9a41fcc-0869-4fa3-93e5-7372b74b5dd1" />

---

## 📊 Outcome

- Successfully built a scalable and highly available 3-tier architecture
- Improved system reliability using load balancing and auto scaling
- Ensured security using VPC and private subnet design
- Gained hands-on experience with real-world AWS architecture

---

## 💡 Key Learnings

- Deep understanding of VPC and networking
- Hands-on experience with Load Balancers and Auto Scaling
- Working with multi-tier cloud architecture
- Database integration with backend services
- Real-world cloud deployment practices

---

## 🧑‍💻 Author
Sumant Swain

---
