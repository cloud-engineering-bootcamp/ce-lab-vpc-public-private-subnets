# Connectivity Test

## 1. Public Subnet Test

An EC2 instance was launched in the public subnet.

### Test: Internet Access

Command:

```bash
ping -c 3 google.com
```

Result:

* Successful response received

### Test: HTTP Request

```bash
curl ifconfig.me
```

Result:

* Returned public IP address

Conclusion:

* Public subnet has internet access via Internet Gateway.

---

## 2. Private Subnet Test

An EC2 instance was launched in the private subnet.

### Test: Internet Access

```bash
ping -c 3 google.com
```

Result:

* Request timed out / no response

Conclusion:

* Private subnet has no direct internet access (expected behavior).

---

## 3. SSH Connectivity Test

### Bastion / Public Instance

* Successfully connected via SSH from local machine

### Private Instance

* Not directly accessible from the internet
* Requires bastion host or VPN (not implemented)

---

## Final Conclusion

* Public subnets allow outbound internet access via Internet Gateway.
* Private subnets are isolated and do not allow direct internet access.
* Network architecture behaves as expected.

