# Connectivity Tests

This document describes how to validate that public subnets have internet access and private subnets are properly isolated.

---

## Prerequisites

```bash
# Store your subnet and security group IDs
PUBLIC_SUBNET_1=subnet-0ca407a4b0bb5a224
PRIVATE_SUBNET_1=subnet-0747638db7ecc4825
VPC_ID=vpc-0bf2cbef40f848612
KEY_NAME=your-key-pair-name   # replace with your EC2 key pair
```

---

## Step 1 — Create a Security Group

```bash
SG_ID=$(aws ec2 create-security-group \
  --group-name connectivity-test-sg \
  --description "SG for connectivity testing" \
  --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

# Allow SSH inbound (so you can log in to the public instance)
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp --port 22 --cidr 0.0.0.0/0

# Allow all outbound (default, but make it explicit)
aws ec2 authorize-security-group-egress \
  --group-id $SG_ID \
  --protocol -1 --port -1 --cidr 0.0.0.0/0

echo "Security Group: $SG_ID"
```

---

## Step 2 — Launch Test Instances

```bash
# Latest Amazon Linux 2023 AMI (eu-central-1)
AMI_ID=$(aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=al2023-ami-*-x86_64" \
             "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
  --output text)

echo "Using AMI: $AMI_ID"

# Launch instance in PUBLIC subnet
PUBLIC_INSTANCE=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t3.micro \
  --subnet-id $PUBLIC_SUBNET_1 \
  --security-group-ids $SG_ID \
  --key-name $KEY_NAME \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=test-public}]' \
  --query 'Instances[0].InstanceId' --output text)

# Launch instance in PRIVATE subnet
PRIVATE_INSTANCE=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t3.micro \
  --subnet-id $PRIVATE_SUBNET_1 \
  --security-group-ids $SG_ID \
  --key-name $KEY_NAME \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=test-private}]' \
  --query 'Instances[0].InstanceId' --output text)

echo "Public instance:  $PUBLIC_INSTANCE"
echo "Private instance: $PRIVATE_INSTANCE"

# Wait for instances to be running
aws ec2 wait instance-running --instance-ids $PUBLIC_INSTANCE $PRIVATE_INSTANCE
echo "Both instances are running."
```

---

## Step 3 — Get IP Addresses

```bash
# Public instance — gets a public IP because subnet has map-public-ip-on-launch enabled
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids $PUBLIC_INSTANCE \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

PRIVATE_IP=$(aws ec2 describe-instances \
  --instance-ids $PRIVATE_INSTANCE \
  --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)

echo "Public instance IP:  $PUBLIC_IP"
echo "Private instance IP: $PRIVATE_IP"
```

> **Expected:** The public instance has a non-empty `PublicIpAddress`. The private instance should show `None` — it has no public IP because its subnet does not auto-assign one and there is no NAT gateway.

---

## Test 1 — Public Instance Can Reach the Internet

SSH into the public instance and run outbound connectivity checks:

```bash
ssh -i ~/.ssh/$KEY_NAME.pem ec2-user@$PUBLIC_IP

# Inside the public instance:

# Test DNS resolution
nslookup google.com
# Expected: returns IP addresses — DNS works

# Test HTTPS connectivity
curl -s --max-time 5 https://checkip.amazonaws.com
# Expected: returns your public IP — internet access confirmed

# Test package manager can reach internet (download only, don't install)
sudo dnf check-update --refresh
# Expected: connects to package repos successfully
```

**Expected result:** All three commands succeed, confirming the public instance has full outbound internet access via the Internet Gateway.

---

## Test 2 — Private Instance Has No Internet Access

The private instance has no public IP, so you cannot SSH to it directly. Use the public instance as a jump host:

```bash
# Copy your key to the public instance (so you can SSH from there to the private instance)
scp -i ~/.ssh/$KEY_NAME.pem ~/.ssh/$KEY_NAME.pem ec2-user@$PUBLIC_IP:~/.ssh/

# SSH to public instance, then hop to private instance
ssh -i ~/.ssh/$KEY_NAME.pem ec2-user@$PUBLIC_IP \
  "ssh -i ~/.ssh/$KEY_NAME.pem -o StrictHostKeyChecking=no ec2-user@$PRIVATE_IP \
  'curl -s --max-time 5 https://checkip.amazonaws.com || echo FAILED_NO_INTERNET'"
```

**Expected result:** The `curl` times out after 5 seconds and prints `FAILED_NO_INTERNET`, confirming the private subnet has no route to the internet.

---

## Test 3 — Private Instance Can Still Reach Public Instance (Intra-VPC)

Private subnets can communicate within the VPC via the local route, even without internet access.

```bash
# From the public instance, ping the private instance's private IP
ssh -i ~/.ssh/$KEY_NAME.pem ec2-user@$PUBLIC_IP \
  "ping -c 4 $PRIVATE_IP"
```

**Expected result:** All 4 pings succeed, confirming intra-VPC communication works correctly across subnets.

---

## Test 4 — Verify Route Tables Programmatically

No EC2 instances needed for this one.

```bash
PUBLIC_RT=rtb-02e91c4aaa22c351a
PRIVATE_RT=rtb-0c1ecb4a179041b79

# Public route table — should have 0.0.0.0/0 -> IGW
echo "=== PUBLIC ROUTE TABLE ==="
aws ec2 describe-route-tables --route-table-ids $PUBLIC_RT \
  --query 'RouteTables[0].Routes[*].[DestinationCidrBlock,GatewayId,State]' \
  --output table

# Private route table — should have ONLY 10.0.0.0/16 -> local
echo "=== PRIVATE ROUTE TABLE ==="
aws ec2 describe-route-tables --route-table-ids $PRIVATE_RT \
  --query 'RouteTables[0].Routes[*].[DestinationCidrBlock,GatewayId,State]' \
  --output table
```

**Expected output:**
```
=== PUBLIC ROUTE TABLE ===
--------------------------------------------
|  10.0.0.0/16  |  local               |  active  |
|  0.0.0.0/0    |  igw-00acff96b4769d667|  active  |

=== PRIVATE ROUTE TABLE ===
--------------------------------------------
|  10.0.0.0/16  |  local  |  active  |
```

---

## Cleanup

After testing, terminate the instances to avoid unnecessary charges:

```bash
aws ec2 terminate-instances --instance-ids $PUBLIC_INSTANCE $PRIVATE_INSTANCE

aws ec2 wait instance-terminated --instance-ids $PUBLIC_INSTANCE $PRIVATE_INSTANCE

aws ec2 delete-security-group --group-id $SG_ID

echo "Cleanup complete."
```

---

## Summary of Results

| Test | Expected | Validates |
|------|----------|-----------|
| Public instance has public IP | Yes | `map-public-ip-on-launch` works |
| Private instance has public IP | No | Private subnet isolation |
| Public instance curl to internet | Success | IGW route working |
| Private instance curl to internet | Timeout/fail | No IGW route in private RT |
| Public → Private ping (private IP) | Success | Local VPC routing works |
| Route table check | Public has IGW route, Private does not | Route table configuration |
