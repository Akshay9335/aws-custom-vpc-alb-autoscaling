# AWS Custom VPC with Load Balancing & Auto Scaling

A highly available AWS network built from scratch using AWS services: a custom VPC with public and private subnets across two Availability Zones, an internet-facing Application Load Balancer, and an Auto Scaling Group of EC2 instances.

LinkedIn project post with diagram and screenshots: https://lnkd.in/p/dmhEitxg

## Architecture diagram

![AWS VPC resource map showing the VPC, public and private subnets across two Availability Zones, route tables and network connections](https://media.licdn.com/dms/image/v2/D5622AQGCYoWWpfbl_Q/feedshare-shrink_800/B56Z8.RYErGUAc-/0/1783456170503?e=2147483647&v=beta&t=N9kIT-Xw-nZtPkVTfyJCJPdmp0N6KE0WLtKIZsLv9f8)

## Architecture
- Custom VPC with CIDR block `10.0.0.0/16`
- 2 public subnets and 2 private subnets across 2 Availability Zones
- Internet Gateway for public subnet internet access
- NAT Gateways so private subnet resources can reach the internet securely
- Separate route tables for public and private subnets
- Internet-facing Application Load Balancer (ALB)
- Auto Scaling Group with desired capacity 2, minimum 1 and maximum 4
- Security Groups controlling inbound traffic on specific ports, including SSH and HTTP/application traffic

## How traffic flows
1. Users send requests to the Application Load Balancer in the public subnets.
2. The ALB forwards traffic to healthy EC2 instances managed by the Auto Scaling Group.
3. Private subnet resources use NAT Gateways for outbound internet access.
4. Security Groups restrict which ports and sources can reach each resource.

## AWS services used
- Amazon VPC
- Amazon EC2
- Application Load Balancer
- Auto Scaling Group
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups

## What I learned
- Designing public and private subnet architecture across multiple Availability Zones
- How route tables control traffic between subnets, the Internet Gateway and NAT Gateways
- How an ALB distributes traffic to healthy instances
- How Auto Scaling maintains desired capacity and improves availability
- Applying least-privilege thinking with Security Groups

## Cleanup
To avoid unnecessary AWS charges after testing, delete the Auto Scaling Group, ALB, NAT Gateways, EC2 instances and then the VPC resources in the correct order.

## Future improvement
Recreate this infrastructure using Terraform so the complete architecture can be deployed and destroyed with code.
