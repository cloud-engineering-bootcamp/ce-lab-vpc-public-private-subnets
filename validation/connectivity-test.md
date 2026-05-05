# Connectivity Test

## Public Subnets

- Route `0.0.0.0/0` points to Internet Gateway: ✅
- Auto-assign public IP enabled: ✅
- Public subnets can reach internet: ✅

## Private Subnets

- No route to Internet Gateway: ✅
- Only local route (`10.0.0.0/16`): ✅
- Private subnets cannot reach internet: ✅

## Commands Used

- `aws ec2 describe-route-tables`
- `aws ec2 describe-subnets`