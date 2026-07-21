# Lab Solution

## VPC Configuration

VPC ID: vpc-0daef5c3fe23956b2

Internet Gateway ID: igw-05d3428a0238a4ddc

---

## Subnets

- PUBLIC SUBNET 1: subnet-068014d3c6d78e9c8
- PUBLIC SUBNET 2: subnet-08599f91885eec410
- PRIVATE SUBNET 1:subnet-01a80ff601e936601
- PRIVATE SUBNET 2: subnet-024422a79ce5baa88
---

## Route Tables

- PUBLIC RT: rtb-03bdf731309be1d31
- PRIVATE RT: rtb-0cb685ef387d6105b
---

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)
---

### Validate Configuration

**Screenshot 1: VPC Dashboard**

![VPC Dashboard](screenshots/01-vpc-dashboard.png)

**Screenshot 2: Subnet List**

![Subnet List](screenshots/02-subnets-list.png)

**Screenshot 3: Internet Gateway Attachement**

![IGW Attached](screenshots/03-igw-attachment.png)

**Screenshot 4: Public Route Table**

![Public Route Table](screenshots/04-public-route-table.png)

**Screenshot 5: Private Route Table**

![Private Route Table](screenshots/05-private-route-table.png)

**Screenshot 6: Resource Map**

![Resource Map](screenshots/06-resource-map.png)

**Verification Checklist:**

- [x] VPC created with 10.0.0.0/16 CIDR
- [x] 4 subnets created (2 public, 2 private) across 2 AZs
- [x] Internet Gateway attached to VPC
- [x] Public route table has route to IGW (0.0.0.0/0 → igw-xxxxx)
- [x] Private route table has only local route (10.0.0.0/16 → local)
- [x] Public subnets associated with public route table
- [x] Private subnets associated with private route table
- [x] Auto-assign public IP enabled for public subnets

## Reflexion Questions

1. **Why use 10.0.0.0/16 instead of 10.0.0.0/24?**

   To have more IPs available for the future to increase the infrastructure

2. **What's the difference between public and private subnets?**

   Public subnets have access to the Internet through the Internet gateway. Private subnets don't, which makes them more secure. 

3. **Why deploy across multiple Availability Zones?**

   To prevent our cloud from failing due to just one specific issue 

4. **How many usable IP addresses are in 10.0.1.0/24?**

   251

5. **Could you add more subnets later without changing the VPC?**

   Yes, we have left space for more subnets. 