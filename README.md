# CodeAlpha_IDS
## Network Intrusion Detection System
CodeAlpha Cyber Security Internship - Task 4

## Tools Used
- Suricata 8.0.5
- Kali Linux
- Custom detection rules

## What This Detects
- ICMP Ping Sweep
- SSH Brute Force
- SQL Injection

## How to Run
1. Install Suricata: sudo apt install suricata
2. Copy custom.rules to /etc/suricata/rules/
3. Run: sudo suricata -c /etc/suricata/suricata.yaml -i eth0 -D
4. Check alerts: sudo tail -f /var/log/suricata/fast.log

## What I Learned
- How IDS works in real network environments
- Writing custom Suricata detection rules
- Difference between IDS and IPS
- Analyzing network traffic and security alerts

