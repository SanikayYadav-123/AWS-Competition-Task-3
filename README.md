# AWS-Competition-Task-3



## Implementation requirements
• Create a custom VPC with CIDR 10.0.0.0/16.
• Create one public subnet with CIDR 10.0.1.0/24.
• Create two private subnets in different Availability Zones: 10.0.2.0/24 and 10.0.3.0/24. Use these for the RDS DB subnet
group.
• Create and attach an Internet Gateway. Configure the public route table with a default route to the Internet Gateway.
• Launch an Ubuntu EC2 instance in the public subnet and configure the approved access method.
• Install Apache (or another approved web server) and publish a customized HTML page displaying the participant's name
and competition identifier.
• Create an Amazon RDS MySQL database using the private DB subnet group. Keep public accessibility disabled.
• Configure the RDS security group to allow TCP port 3306 only from the EC2 security group.
• Connect to RDS from EC2. Create database company_db, create a customers table, insert at least two records and
retrieve them.

# Architecture 
```text
      VPC
       |
       v
    Subnets 
       |
2 Public Subnets & 2 private Subnets
       |
       v
Internet Gateway & Rote Tables
       |
       v
Rds Creation (Multi AZ)
        |
        |
        v
Checking Instances using ALB DNS
        |
        v
Routing Traffic To Healthy EC2
```
## Step One 
# Created VPC In Ohio Availability Zone 
* CIDR = 10.0.0.0/16
* Created 4 subnets - 2 Public and 2 Private In Two avaliability zones
* public subnet 1 CIDR = 10.0.1.0/24
* public subnet 2 CIDR = 10.0.2.0/24
* private subnet 1 CIDR = 10.0.3.0/24
*  private subnet 2 CIDR = 10.0.4.0/24
#  Created Internet Gateway and Route Table 
  - Added route in route table of internet gateway and also associated the public subntes.
  ## Image of VPC Structure
 ![](img-1.png)
