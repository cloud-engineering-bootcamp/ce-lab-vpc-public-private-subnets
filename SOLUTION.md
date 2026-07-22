# Lab Solution: Lab M3.01 - Create VPC with Public and Private Subnets


### Part 1: Plan Your Network (10 min)

CIDR Planning 


VPC:              10.0.0.0/16 (65,536 IPs)

Public Subnets:

- us-east-1a:     10.0.1.0/24 (256 IPs)
- us-east-1b:     10.0.2.0/24 (256 IPs)

Private Subnets:

- us-east-1a:     10.0.11.0/24 (256 IPs)
- us-east-1b:     10.0.12.0/24 (256 IPs)

Reserved for future: 10.0.3.0-10.0.10.255, 10.0.13.0-10.0.255.255


**Repository Structure** 


ce-lab-vpc-networking/
├── README.md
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
