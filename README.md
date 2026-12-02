# Cloud-Architecture-Design-week2

# MyShop - Realtime E-Commerce
## 3-Tier Cloud Architecture on AWS

![Step 1 - Create Bucket](Screenshot%20(39).png)
Region: ap-south-1 (Mumbai)
VPC CIDR: 10.0.0.0/16

## 1. Introduction
MyShop is an online shopping website built on AWS Cloud. It is not hosted on a single server. It is designed in such a way that even if lakhs of users visit at the same time, the website will not go down and will remain secure from hackers.

## 2. Architecture Overview - 3-Tier

### 2.1 Presentation Tier - ALB
All user requests first come to ALB. ALB distributes the traffic equally between both Availability Zones. If one server goes down, the other one continues to work.

### 2.2 Application Tier - EC2
The website code runs on EC2 instances. Auto Scaling is enabled here (Min 2). If load increases, more EC2 instances are created automatically. If load decreases, extra instances are removed.

### 2.3 Data Tier - RDS MySQL
All data like Users, Products, and Orders is stored here. Primary Database is in AZ-1 and Standby Replica is in AZ-2. If Primary fails, Standby automatically becomes Primary. So, no data is lost.

## 3. Components Explanation

Users: People who use the website from mobile or laptop.
Route 53: DNS service of AWS. When user types www.myshop.com, Route 53 converts this domain name into an IP address and sends the user to the ALB.
WAF + Shield: Security guard of the website. WAF blocks bad requests, hacking attempts, and SQL injection. Shield protects from DDoS attacks.
CloudFront + S3: Static files like Images, Videos, CSS are stored in S3. CloudFront delivers them to users very fast from the nearest location.
Internet: Users come from the Internet using HTTPS - Port 443, which is a secure connection.
VPC: Our own private cloud network. No one from outside can directly enter it.
Availability Zone: Two different locations in Mumbai - ap-south-1a and ap-south-1b. If one fails, the other keeps the website running.
Public Subnet: Only ALB is kept here. This is the part visible to the outside world.
Private Subnet: EC2 and RDS are kept here. This part is not visible to the outside world, so it is more secure.

## 4. Data Flow

User - Route 53 - WAF + Shield - CloudFront + S3 - Internet - ALB - EC2 - RDS MySQL

1. User types www.myshop.com.
2. Route 53 converts the name into an IP and sends the user to AWS.
3. Request first passes through WAF + Shield, which checks if the request is safe or a hacking attempt.
4. Static images come from S3 / CloudFront.
5. Request goes to ALB through secure HTTPS.
6. ALB forwards the request to EC2.
7. If EC2 needs data, it takes it from RDS.
8. Finally, the answer goes back to the User.

## 5. High Availability
- Because we use 2 Availability Zones, the website remains ON even if one zone fails.
- Auto Scaling increases EC2 when traffic is high.
- RDS has a Standby Replica, so data is never lost.

## 6. Security
- WAF blocks hacking attacks.
- Shield protects from DDoS attacks.
- EC2 and RDS are in Private Subnet, so no outsider can directly access them.
- Only ALB can talk to EC2, and only EC2 can talk to RDS.
- Users use HTTPS - Port 443, so data is encrypted.

## 7. Conclusion
With this architecture, the MyShop website has become fast, secure, and highly available. Due to Route 53, WAF, Auto Scaling, and Multi-AZ, the website can handle high traffic and remains protected from attacks without going down.
