# ce-lab-vpc-networking

VPC with public and private subnets across 3 Availability Zones — Lab M3.01 submission.

---

## Network Design

The VPC uses a `10.0.0.0/16` CIDR, giving 65,536 IP addresses to grow into. It is split across three Availability Zones in `eu-central-1`, with one public and one private subnet per AZ. Public subnets route internet traffic through an Internet Gateway; private subnets have no such route and are isolated from the internet.

### CIDR Planning

```
VPC:              10.0.0.0/16

Public Subnets:
  eu-central-1a:  10.0.1.0/24   (251 usable IPs)
  eu-central-1b:  10.0.2.0/24   (251 usable IPs)
  eu-central-1c:  10.0.3.0/24   (251 usable IPs)

Private Subnets:
  eu-central-1a:  10.0.11.0/24  (251 usable IPs)
  eu-central-1b:  10.0.12.0/24  (251 usable IPs)
  eu-central-1c:  10.0.13.0/24  (251 usable IPs)

Reserved for future use: 10.0.4.0/24 – 10.0.10.0/24, 10.0.14.0/24 – 10.0.255.0/24
```

---

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)

---

## Step-by-Step Process

1. Created the VPC (`10.0.0.0/16`) and enabled DNS hostnames.
2. Created an Internet Gateway and attached it to the VPC.
3. Created 3 public subnets (one per AZ) and enabled auto-assign public IP on each.
4. Created 3 private subnets (one per AZ) with no public IP assignment.
5. Created a public route table with a `0.0.0.0/0 → IGW` route and associated the 3 public subnets.
6. Created a private route table with only the local route and associated the 3 private subnets.

> Note: The lab README targets `us-east-1`, but the AWS account is scoped to `eu-central-1`. The availability zone names were adjusted accordingly (`eu-central-1a/b/c`). This was the only deviation from the instructions.

---

## Challenges and Solutions

**Wrong region on first subnet creation**
The initial `create-subnet` call used `us-east-1a`, which returned an `InvalidParameterValue` error because the account is configured for `eu-central-1`. Fixed by switching all AZ references to `eu-central-1a/b/c`.

**Lab asks for 4 subnets, diagram shows 6**
The lab's base requirement is 2 AZs × 2 subnet types = 4 subnets. The bonus challenge is to extend to 3 AZs. The full 6-subnet setup was implemented to complete the bonus.

---

## Reflection Questions

**1. Why use 10.0.0.0/16 instead of 10.0.0.0/24?**
A /16 gives you 65,536 addresses, so you have room to add dozens of subnets as the infrastructure grows without having to recreate the VPC. A /24 would be exhausted very quickly once you start splitting it into subnets.

**2. What's the difference between public and private subnets?**
The only real difference is the route table. Public subnets have a route sending internet-bound traffic to the IGW; private subnets don't, so there's simply no path in or out to the internet.

**3. Why deploy across multiple Availability Zones?**
If one AZ goes down (hardware failure, power outage, etc.), your workload keeps running in the other AZs. It's the simplest way to get high availability without doing anything complicated.

**4. How many usable IP addresses are in 10.0.1.0/24?**
256 total minus 5 that AWS reserves (network address, VPC router, DNS, future use, broadcast) = 251 usable addresses per subnet.

**5. Could you add more subnets later without changing the VPC?**
Yes. The VPC's /16 block has hundreds of unused /24 ranges available (e.g. 10.0.4.0/24 through 10.0.10.0/24 are completely free), so new subnets can be added at any time without touching the VPC or existing subnets.

---

## Repository Structure

```
ce-lab-vpc-networking/
├── SOLUTION.md
├── architecture-diagram.png
├── network-config/
│   ├── vpc-config.txt
│   ├── subnet-config.txt
│   └── route-tables.txt
├── screenshots/
│   ├── 01-vpc-dashboard.png
│   ├── 02-subnets-list.png
│   ├── 03-igw-attachment.png
│   ├── 04-public-route-table.png
│   ├── 05-private-route-table.png
│   └── 06-resource-map.png
└── validation/
    └── connectivity-test.md
```
