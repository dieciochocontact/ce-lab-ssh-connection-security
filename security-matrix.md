# Security Configuration Matrix

## Instance Details
- Instance ID: i-0f23069efacb37c6a
- Instance Type: t3.micro
- Public IP: 44.192.42.248
- Private IP: 172.31.63.91

## Security Group: week2-web-server-sg

### Inbound Rules
| Protocol | Port | Source | Purpose | Risk Level |
|----------|------|--------|---------|------------|
| TCP | 22 | 46.25.214.175/32 | SSH admin access | Low (restricted IP) |
| TCP | 80 | 0.0.0.0/0 | Public web traffic | Low (expected) |

### Outbound Rules
| Protocol | Port | Destination | Purpose |
|----------|------|-------------|---------|
| All | All | 0.0.0.0/0 | Unrestricted egress |

## Security Assessment
- ✅ SSH restricted to specific IP
- ✅ No unnecessary ports open
- ✅ HTTP enabled for web server purpose
- ✅ Password authentication disabled
- ✅ Public key authentication enabled
- ⚠️ PermitRootLogin enabled (default Amazon Linux)
- ⚠️ Consider restricting outbound traffic

## Recommendations
1. Add monitoring alerts for SSH attempts
2. Consider using Session Manager instead of SSH
3. Enable VPC Flow Logs
4. Disable PermitRootLogin in sshd_config