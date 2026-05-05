# Connectivity Test Results

**Date:** 2026-05-05  
**Region:** eu-central-1  
**VPC:** vpc-0bf2cbef40f848612

---

## Infrastructure Used

| Resource | ID / Value |
|----------|------------|
| Public Instance | i-03da7f6af8b9e80ee (`test-public`) |
| Private Instance | i-0ae6f5ad33316f9ed (`test-private`) |
| Public Instance IP | 3.79.63.196 (public) / 10.0.1.8 (private) |
| Private Instance IP | 10.0.11.176 (private only) |
| AMI | ami-0011dcef468749130 (Amazon Linux 2023) |
| Instance Type | t3.micro |
| Security Group | sg-00e42c0a41fff38d9 |

---

## Test 1 — IP Address Assignment

**Objective:** Confirm the public instance gets a public IP and the private instance does not.

| Instance | Subnet | Public IP | Result |
|----------|--------|-----------|--------|
| test-public | public-subnet-1a | 3.79.63.196 | PASS |
| test-private | private-subnet-1a | None | PASS |

The public subnet's `map-public-ip-on-launch` attribute correctly assigned a public IP to the public instance. The private instance received only a private IP (`10.0.11.176`), confirming it is not directly reachable from the internet.

---

## Test 2 — Public Instance Internet Access

**Objective:** Confirm the public instance can reach the internet through the Internet Gateway.

**Method:** SSH into the public instance and run two outbound checks.

```
ssh -i my-third-key.pem ec2-user@3.79.63.196
```

**Test 2a — ICMP to 8.8.8.8 (Google DNS)**
```
[ec2-user@ip-10-0-1-8 ~]$ ping 8.8.8.8
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=1.02 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=116 time=1.02 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=116 time=1.03 ms
3 packets transmitted, 3 received, 0% packet loss
```
**Result: PASS** — outbound ICMP reaches the internet with low latency (~1ms).

**Test 2b — HTTPS to checkip.amazonaws.com**
```
[ec2-user@ip-10-0-1-8 ~]$ curl -s --max-time 5 https://checkip.amazonaws.com
3.79.63.196
```
**Result: PASS** — the returned IP matches the instance's public IP, confirming outbound HTTPS works and that traffic exits via the Internet Gateway.

---

## Test 3 — Private Instance Has No Internet Access

**Objective:** Confirm the private instance cannot reach the internet (no IGW route in private route table).

**Method:** Used the public instance as a jump host to reach the private instance, then attempted an outbound curl.

```bash
ssh -i ~/.ssh/my-third-key.pem ec2-user@3.79.63.196 \
  "ssh -i ~/.ssh/my-third-key.pem -o StrictHostKeyChecking=no ec2-user@10.0.11.176 \
  'curl -s --max-time 5 https://checkip.amazonaws.com || echo FAILED_NO_INTERNET'"
```

```
Warning: Permanently added '10.0.11.176' (ED25519) to the list of known hosts.
FAILED_NO_INTERNET
```

**Result: PASS** — curl timed out after 5 seconds and returned `FAILED_NO_INTERNET`. The private instance has no route to the internet, as expected from the private route table containing only the local `10.0.0.0/16` route.

---

## Summary

| Test | Description | Result |
|------|-------------|--------|
| 1 | Public instance receives public IP | PASS |
| 1 | Private instance has no public IP | PASS |
| 2a | Public instance can ping internet (8.8.8.8) | PASS |
| 2b | Public instance curl returns its own public IP | PASS |
| 3 | Private instance cannot reach internet | PASS |

All tests passed. Public subnets have internet access via the Internet Gateway; private subnets are correctly isolated with no outbound internet route.

---

## Notes

- `nslookup` was not available on Amazon Linux 2023 by default — `ping` and `curl` were used instead and are sufficient to validate connectivity.
- The egress rule `authorize-security-group-egress` returned a duplicate error during setup because AWS creates a default allow-all egress rule automatically when a security group is created. This is expected behavior and did not affect the tests.
- The key pair name in AWS does not include the `.pem` extension — using `my-third-key.pem` as the `--key-name` value caused an `InvalidKeyPair.NotFound` error; corrected to `my-third-key`.
