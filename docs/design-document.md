

---

1. DESIGN DOCUMENT - NETWORKING AND ACCESS DESIGN

*Project:* Two-Tier Application - Secure Network Design
*Platform:* AWS (Free Tier Friendly)

*1.1 Architecture Overview:*
Aamhi 2-tier app sathi VPC banavtoy.
- *Tier 1 - Web Tier (Public):* EC2 / ALB - Lokanna disnara bhag
- *Tier 2 - Data Tier (Private):* RDS Database - Fakt aatun access

*1.2 VPC Design:*
- *VPC CIDR:* 10.0.0.0/16
- *Region:* ap-south-1 (Mumbai)
- *AZs:* 2 AZs vaprayche - ap-south-1a aani ap-south-1b (High Availability sathi)

*1.3 Subnets:*
Subnet	CIDR	Type	Purpose
Public Subnet A	10.0.1.0/24	Public	ALB + Bastion
Public Subnet B	10.0.2.0/24	Public	ALB (2nd AZ)
Private App Subnet A	10.0.11.0/24	Private	App Server
Private App Subnet B	10.0.12.0/24	Private	App Server (2nd AZ)
Private DB Subnet A	10.0.21.0/24	Private	RDS Primary
Private DB Subnet B	10.0.22.0/24	Private	RDS Standby
*1.4 Routing:*
- *Public Route Table:* 0.0.0.0/0 -> Internet Gateway (IGW)
- *Private Route Table:* 0.0.0.0/0 -> NAT Gateway (Fakt update sathi baher jayla, baherun aat yayla nahi)
- *DB Subnet:* Kuthlahi Internet Route Nahi. 100% Isolated.

*1.5 Security Groups (Firewall):*
- *ALB SG:* Inbound 80, 443 from 0.0.0.0/0, Outbound to App SG only
- *App SG:* Inbound 8080 fakt ALB SG kadun, Outbound to DB SG only
- *DB SG:* Inbound 5432 fakt App SG kadun, Baherun koni nahi

*1.6 Secrets Management:*
Password, API Key kadhich code madhe nahi.
- *AWS Secrets Manager* madhe DB password thevla ahe
- App la fakt `secretsmanager:GetSecretValue` permission ahe, to pan fakt tya ekach secret sathi
- `.env` file GitHub var kadhich takaychi nahi, `.gitignore` madhe takli ahe

---

2. POLICY DOCUMENTS

*2.1 App Server IAM Policy - Least Privilege:*
App la fakt secret vachaycha aani log takaycha adhikar.
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["secretsmanager:GetSecretValue"],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:prod/db-password-*"
    },
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:*:*:log-group:/app/*"
    },
    {
      "Effect": "Deny",
      "Action": ["rds:DeleteDBInstance", "ec2:TerminateInstances", "iam:*"],
      "Resource": "*"
    }
  ]
}
*2.2 Developer Policy - Read Only:*
Developer la fakt baghaycha adhikar, badlaycha nahi.
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:Describe*", "rds:Describe*"],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": ["secretsmanager:GetSecretValue"],
      "Resource": "*"
    }
  ]
}
*2.3 Network ACL Rules:*
- Public NACL: 80, 443 Allow, Baki Deny
- Private NACL: Fakt VPC madhun yenara traffic Allow, Baki Deny

---


