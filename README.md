# Network Enumeration Lab – Metasploitable 2

## Overview

This repository contains the technical report and evidence for a network enumeration lab conducted as part of a Cybersecurity course.

The lab focuses on identifying open ports, running services, operating system information, user accounts, shared resources and other network-related information on an intentionally vulnerable machine, **Metasploitable 2**.

## Lab Environment

| Component | Description |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Attacker Machines | Windows 11 and Kali Linux |
| Target Machine | Metasploitable 2 |
| Target IP | `192.168.56.105` |
| Network | Host-only |

## Tools Used

- Nmap
- Nbtstat
- Ping
- Telnet
- FTP Client
- Enum4linux
- RPCinfo

## Challenges

A total of **10 enumeration challenges** were successfully completed.

The activities included:

- NetBIOS enumeration
- Fast port scanning
- TTL-based OS fingerprinting
- FTP banner grabbing
- Anonymous FTP login
- SMB enumeration
- User and share enumeration
- Service version detection
- OS detection
- RPC enumeration

Two additional challenges involving DNS and SNMP enumeration were attempted but not completed successfully.

## Report

The full technical report, including commands, enumeration results, analysis and supporting screenshots, is available here:

[`network-enumeration-report.md`](report/network-enumeration-report.md)

## Disclaimer

This project was conducted in an isolated virtual lab environment using Metasploitable 2 for educational purposes.

All enumeration activities were performed against the intentionally vulnerable lab machine. This repository is intended solely for cybersecurity learning and practical training.
