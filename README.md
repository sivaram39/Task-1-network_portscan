# Task 1 - Scan Your Local Network for Open Ports

## About the Task

In this task, I used Nmap to scan my local network and identify the open TCP ports on the devices connected to it. The purpose of this task was to understand how port scanning works and to learn about the services running on a network.

## Tool Used

- Nmap
- Command Prompt
- Wireshark (optional)

## Command Used

```bash
nmap -sS -oN scan.txt 10.12.147.0/24
```

## Scan Result

The scan found one active device on my network.

**IP Address:** 10.12.147.xxx

Open ports found:

- 135 - MSRPC
- 139 - NetBIOS Session Service
- 445 - Microsoft-DS (SMB)
- 3306 - MySQL

## What I Learned

- Port 135 is used for Microsoft Remote Procedure Call services.
- Port 139 is related to NetBIOS and file sharing.
- Port 445 is used for SMB file sharing and should be secured because it can be targeted by attackers.
- Port 3306 is used by MySQL databases, so it should be protected with strong authentication.

## Conclusion

This task helped me understand how Nmap discovers open ports and active hosts in a network. I also learned that open ports reveal the services running on a system, which is useful for both network administration and security assessments. Understanding these services is important because unnecessary or poorly secured ports can increase security risks.

## Files Included

- scan.txt
- README.md
- capture.pcapng
