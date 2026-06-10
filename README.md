# M2.02 - SSH Connection and Security Best Practices

## Learning Objectives
- Practice secure SSH connection techniques
- Configure SSH config file for easier connections
- Test and troubleshoot security group rules
- Implement SSH security best practices

## Description
This lab covers professional SSH management practices including SSH config file setup, security group testing, file transfers with SCP, and SSH server auditing.

## Architecture
```mermaid
graph LR
    A[Local Machine] -->|ssh bootcamp-web| B[SSH Config]
    B -->|ec2-user@44.192.42.248| C[EC2 Instance]
    A -->|scp| C
    D[Security Group] -->|Allow port 22 from my IP| C
    D -->|Allow port 80 from anywhere| C
    D -->|Block ICMP, port 3306| E[Blocked]
```

## SSH Config Setup
Created `~/.ssh/config` with alias `bootcamp-web` to simplify connections:
```bash
# Before
ssh -i ~/claveoreja.pem ec2-user@44.192.42.248

# After
ssh bootcamp-web
```

## Security Tests Results
| Test | Protocol/Port | Result |
|------|--------------|--------|
| SSH | TCP 22 | ✅ Connected |
| HTTP | TCP 80 | ✅ 200 OK |
| Ping | ICMP | ❌ Blocked |
| MySQL | TCP 3306 | ❌ Blocked |

## SCP File Transfer
```bash
# Copy file to instance
scp test-file.txt bootcamp-web:~/

# Verify on instance
ssh bootcamp-web "cat ~/test-file.txt"
```

## SSH Security Audit
- ✅ PasswordAuthentication: no
- ✅ PubkeyAuthentication: yes
- ⚠️ PermitRootLogin: yes (Amazon Linux default)

## Files
- `ssh-config.txt` — SSH config file
- `security-test-results.txt` — Security group test results
- `file-transfer-log.txt` — SCP commands and results
- `ssh-config-audit.txt` — SSH daemon configuration
- `security-matrix.md` — Security configuration matrix
- `connect-bootcamp.sh` — Connection script
- `ssh-troubleshooting-guide.md` — Troubleshooting guide