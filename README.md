# AWS Competition Task 3 – Highly Available AWS Infrastructure

## Project Overview

This project demonstrates the implementation of a highly available AWS infrastructure designed to keep an application accessible even if one Availability Zone experiences a failure.

The infrastructure uses an Application Load Balancer to distribute incoming traffic across EC2 instances deployed in separate Availability Zones. Amazon RDS is configured for Multi-AZ deployment to provide database availability and resilience.

## Architecture

```mermaid
flowchart TD
    U[Internet Users] --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]

    subgraph VPC["VPC - 10.0.0.0/16"]
        subgraph AZ1["Availability Zone 1"]
            PUB1["Public Subnet 1<br/>10.0.1.0/24"]
            PRIV1["Private Subnet 1<br/>10.0.3.0/24"]
            EC1["EC2 Instance 1"]
        end

        subgraph AZ2["Availability Zone 2"]
            PUB2["Public Subnet 2<br/>10.0.2.0/24"]
            PRIV2["Private Subnet 2<br/>10.0.4.0/24"]
            EC2["EC2 Instance 2"]
        end

        ALB --> EC1
        ALB --> EC2
        EC1 --> RDS["Amazon RDS<br/>Multi-AZ"]
        EC2 --> RDS
    end
```

## Step 1 – Created VPC and Subnets

Created a VPC in the Ohio Region (us-east-2).

- **VPC CIDR:** 10.0.0.0/16
- Created four subnets across two Availability Zones.
- Two public subnets for the Application Load Balancer.
- Two private application subnets for the EC2 instances.

### Diagram 

![](diag.png)

### Subnet Configuration

| Subnet | CIDR | Type |
|---|---|---|
| Public Subnet 1 | 10.0.1.0/24 | Public |
| Public Subnet 2 | 10.0.2.0/24 | Public |
| Private Subnet 1 | 10.0.3.0/24 | Private |
| Private Subnet 2 | 10.0.4.0/24 | Private |

### Screenshot 1 – VPC Architecture

![VPC Architecture](ss-1.png)

<sub>This screenshot shows the VPC and subnet configuration across two Availability Zones, providing the network foundation for the highly available infrastructure.</sub>

---

## Step 2 – Deployed EC2 Instances Across Two Availability Zones

- Deployed two EC2 application instances across separate Availability Zones.
- EC2 Instance 1 was deployed in the first Availability Zone.
- EC2 Instance 2 was deployed in the second Availability Zone.
- Configured both instances to serve the same test application.

### Screenshot 2 – EC2 Deployment Across Two Availability Zones

![EC2 Deployment](ss-2.png)

<sub>This screenshot demonstrates the deployment of two EC2 instances across separate Availability Zones to provide redundancy and support application availability.</sub>

---

## Step 3 – Created Application Load Balancer

- Created an internet-facing Application Load Balancer.
- Selected both public subnets across two Availability Zones.
- Configured the ALB to distribute incoming HTTP traffic to the registered EC2 instances.

### Screenshot 3 – Application Load Balancer

![Application Load Balancer](ss-3.png)

<sub>This screenshot shows the Application Load Balancer configured across two public subnets, providing a single entry point for incoming application traffic.</sub>

---

## Step 4 – Configured Target Group and Security Groups

- Created a target group and registered the EC2 instances.
- Configured HTTP health checks using the application health path.
- Configured the ALB security group to allow HTTP traffic from the internet.
- Configured the EC2 security group to allow application traffic only from the ALB security group.
- Verified the target health status.

### Screenshot 4 – ALB Security Group

![ALB Security Group](ss-4.png)

<sub>This screenshot shows the security group configuration for the Application Load Balancer, allowing incoming HTTP traffic while the EC2 instances are protected by their own security group rules.</sub>

---

## Step 5 – Configured Amazon RDS Multi-AZ

- Configured Amazon RDS for Multi-AZ deployment.
- Used an appropriate DB subnet group spanning the required Availability Zones.
- Kept the database private and inaccessible directly from the internet.

### Screenshot 5 – RDS Multi-AZ Configuration

![RDS Multi-AZ](ss-5.png)

<sub>This screenshot demonstrates the RDS Multi-AZ configuration, providing database resilience across Availability Zones.</sub>

---

## Step 6 – Accessed the Application Using ALB DNS

Accessed the application using the DNS name of the Application Load Balancer.

**ALB DNS:** http://task-3-alb-688325028.us-east-2.elb.amazonaws.com/

- Accessed the application through the ALB DNS endpoint.
- Verified that the application was accessible through the load balancer.

### Screenshot 6 – Application Access Through ALB DNS

![Application Access Through ALB](ss-6.jpeg)

<sub>This screenshot verifies that the application is accessible through the ALB DNS endpoint, confirming that the load balancer successfully forwards incoming traffic to the application instances.</sub>

---

## Step 7 – Tested Application Availability

- Stopped the web service on one EC2 instance without terminating the instance.
- Verified that the target became unhealthy in the target group.
- Confirmed that the ALB stopped routing traffic to the unhealthy target.
- Verified that the healthy EC2 instance continued serving application requests through the ALB DNS endpoint.

This test demonstrated the health-check-based traffic routing of the Application Load Balancer.

---

## Key AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Created an isolated network environment |
| Subnets | Distributed resources across Availability Zones |
| Internet Gateway | Enabled internet connectivity for public-facing resources |
| EC2 | Hosted the application |
| Application Load Balancer | Distributed traffic across healthy targets |
| Target Group | Registered EC2 targets and monitored health |
| Security Groups | Controlled inbound and outbound traffic |
| Amazon RDS | Provided managed database service with Multi-AZ deployment |

---

## Expected Outcome

- Application accessible through the ALB DNS endpoint.
- Incoming traffic routed to healthy EC2 targets.
- EC2 application instances distributed across two Availability Zones.
- ALB deployed across two public subnets.
- Application instances protected through security group restrictions.
- Amazon RDS configured for Multi-AZ deployment.
- Application continued serving requests when one EC2 application target became unhealthy.

---

## Conclusion

This project demonstrates the implementation of a highly available AWS infrastructure using VPC networking, EC2, Application Load Balancer, security groups and Amazon RDS Multi-AZ.

By distributing application resources across Availability Zones and verifying target health, the infrastructure demonstrates redundancy, traffic distribution and fault tolerance.

**Task Completed**
