# Network Enumeration Lab Report

**Module:** Cyber Security  
**Lab Title:** Network Enumeration  
**Target Machine:** Metasploitable 2  
**Attacker Machines:** Windows 11 and Kali Linux  
**Virtualization Platform:** Oracle VirtualBox  
**Target IP Address:** `192.168.56.105`  
**Network Configuration:** Host-only Network  

---

# 1. Introduction

Network enumeration is an important phase of cybersecurity assessment. It involves gathering information about a target system, including its network services, open ports, operating system, user accounts, shared resources and other available information.

This lab focuses on performing network enumeration against a deliberately vulnerable machine, Metasploitable 2. The assessment was conducted using Windows 11 and Kali Linux as attacker environments, with Oracle VirtualBox used to manage the virtual machines.

Various enumeration tools and commands were used to identify the services running on the target, retrieve service banners, examine SMB and NetBIOS information, identify RPC services and perform operating system fingerprinting.

The purpose of this lab is to understand how network enumeration works and how the information gathered can help identify potential security weaknesses in a system.

# 2. Objectives

The objectives of this lab are:

1. To configure attacker and victim virtual machines in an isolated network.
2. To verify network connectivity between the attacker and target machines.
3. To perform port scanning and service detection using Nmap.
4. To identify the target operating system using TTL analysis and OS fingerprinting.
5. To enumerate NetBIOS and SMB information.
6. To identify FTP service information and test anonymous FTP access.
7. To enumerate user accounts and shared resources using Enum4linux.
8. To identify RPC services and their associated ports.
9. To understand the information that can be obtained through network enumeration.
10. To document the findings in a technical report.

# 3. Lab Environment and Requirements

## 3.1 Hardware and Software

The following hardware and software were used:

| Component | Description |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Software | Oracle VirtualBox |
| Attacker Machine 1 | Windows 11 |
| Attacker Machine 2 | Kali Linux |
| Victim Machine | Metasploitable 2 |
| Network Type | Host-only Network |
| Target IP Address | 192.168.56.105 |
| Subnet Mask | 255.255.255.0 |
| Network Address | 192.168.56.0/24 |

## 3.2 Network Configuration

All virtual machines were configured to communicate through a Host-only Network.

The Host-only Network allows the virtual machines and host system to communicate through an isolated virtual network without exposing the lab environment directly to the external network.

The target machine was assigned the following network configuration:

| Configuration | Value |
|---|---|
| IP Address | 192.168.56.105 |
| Subnet Mask | 255.255.255.0 |
| Network Address | 192.168.56.0/24 |
| Network Type | Host-only |

## 3.3 Target Machine

The victim machine used in this assessment was Metasploitable 2.

Metasploitable 2 is an intentionally vulnerable Linux virtual machine designed for security training and penetration testing practice. It contains several vulnerable services that can be examined through network scanning and enumeration.

The target IP address was identified as:

`192.168.56.105`

# 4. VirtualBox Configuration

The attacker and victim machines were configured using Oracle VirtualBox. Their network adapters were configured to use the same Host-only Network so that they could communicate with one another.

## 4.1 Windows 11 Attacker Configuration

The Windows 11 environment was configured to use the Host-only Network.

The network adapter configuration was checked to ensure that the machine could communicate with the target.

**Screenshot: Windows 11 Virtual Machine Configuration**

<img width="615" height="618" alt="image" src="https://github.com/user-attachments/assets/5f06100a-072a-4ac7-9881-c1c8644b02be" />

**Screenshot: Windows Network Adapter Configuration**

<img width="970" height="642" alt="image" src="https://github.com/user-attachments/assets/7af6f816-b582-4539-9b22-ea39951b3808" />

## 4.2 Kali Linux Attacker Configuration

Kali Linux was configured using the same Host-only Network.

This environment was used for Linux-based enumeration tools such as Enum4linux and RPCinfo, as well as Nmap and Ping.

**Screenshot: Kali Linux Virtual Machine Configuration**

<img width="612" height="618" alt="image" src="https://github.com/user-attachments/assets/a12c0bfa-e341-4cb0-8063-f32f670027c2" />

**Screenshot: Kali Linux Network Adapter Configuration**

<img width="981" height="648" alt="image" src="https://github.com/user-attachments/assets/e1c07550-1584-4b4d-bbba-4d3391793ade" />

## 4.3 Metasploitable 2 Victim Configuration

Metasploitable 2 was configured to use the same Host-only Network as both attacker environments.

Its assigned IP address was:

`192.168.56.105`

**Screenshot: Metasploitable 2 Virtual Machine Configuration**

<img width="611" height="610" alt="image" src="https://github.com/user-attachments/assets/e2dfcbec-36f1-4bd8-b8f1-96950998c71b" />

**Screenshot: Metasploitable 2 Network Adapter Configuration**

<img width="972" height="642" alt="image" src="https://github.com/user-attachments/assets/91374e72-6260-4f35-9193-15b6087b86bf" />

## 4.4 Network Connectivity Verification

Before conducting the enumeration activities, network connectivity was tested using the Ping command.

**From Kali Linux:**

```bash
ping -c 4 192.168.56.105
```
<img width="667" height="506" alt="image" src="https://github.com/user-attachments/assets/83a9ceb8-303f-4781-a18e-3a5839bc7a72" />

**From Windows:**

```cmd
ping -n 4 192.168.56.105
```
<img width="991" height="385" alt="image" src="https://github.com/user-attachments/assets/d529c3fd-5f6b-4c8d-ac1c-4062d4faa81b" />

Both environments successfully received four replies from the target machine, with no packet loss.

This confirmed that the attacker environments could communicate with Metasploitable 2.

# 5. Tools and Environment Preparation

Several network enumeration tools were used throughout the lab. The tools were prepared and verified in their respective environments before conducting the challenges.

## 5.1 Tools Used

| Tool | Environment | Purpose |
|---|---|---|
| Nmap | Windows 11 and Kali Linux | Port scanning, service detection and OS fingerprinting |
| Nbtstat | Windows 11 | NetBIOS enumeration |
| Ping | Windows 11 and Kali Linux | Network connectivity testing and TTL observation |
| Telnet Client | Windows 11 | Connecting to the target's FTP service to retrieve its banner |
| FTP Client | Windows 11 | Testing FTP authentication and directory access |
| Enum4linux | Kali Linux | SMB, NetBIOS, user and share enumeration |
| RPCinfo | Kali Linux | Identifying RPC services and their associated ports |

## 5.2 Windows Environment Preparation

The Windows environment was prepared for network scanning and enumeration.

- **Nmap:** Available and verified using `nmap --version`. The installed version was 7.993.
- **Telnet Client:** Initially unavailable and enabled through Windows Features.
- **FTP Client:** Available as a built-in Windows command-line utility.
- **Nbtstat and Ping:** Available through Windows Command Prompt without additional installation.

Verification commands:

```cmd
nmap --version
telnet
ftp
```

## 5.3 Kali Linux Environment Preparation

Kali Linux was used for network scanning and Linux-based enumeration.

The following tools were used:

- Nmap
- Enum4linux
- RPCinfo
- Ping

Tool availability was checked using:

```bash
nmap --version
enum4linux
rpcinfo -h
```

## 5.4 Preparation Summary

The required tools were made available in their respective environments before the enumeration activities began. Telnet Client was enabled in Windows, while the other tools were accessed through available Windows and Kali Linux utilities.

The report focuses on the enumeration challenges and their findings rather than providing separate installation procedures for each tool.

# 6. Enumeration Challenges and Results

A total of 10 challenges were successfully completed. Each challenge involved using different commands and tools to retrieve information from the target machine.

## Challenge 1: NetBIOS Enumeration

### Objective

To retrieve NetBIOS information from the target machine using the Nbtstat command.

### Command Used

```cmd
nbtstat -A 192.168.56.105
```

### Results

The command successfully retrieved NetBIOS information from the target machine.

The following information was identified:

| NetBIOS Name | Type | Description |
|---|---|---|
| METASPLOITABLE | `<00>` | Workstation Service |
| METASPLOITABLE | `<03>` | Messenger Service |
| METASPLOITABLE | `<20>` | File Server Service |
| WORKGROUP | `<00>` | Workgroup Name |
| WORKGROUP | `<1E>` | Browser Service Elections |

The target machine was identified as `METASPLOITABLE`, and it belonged to the `WORKGROUP` workgroup.

### Analysis

NetBIOS enumeration allows an attacker to retrieve information about a machine's network identity and available services.

The results revealed the target's computer name and workgroup information. The presence of the File Server Service entry also indicated that the target provided file-sharing functionality.

### Evidence

<img width="897" height="415" alt="image" src="https://github.com/user-attachments/assets/db21ac7e-f448-40ee-9311-58c64d2bc298" />

---

## Challenge 2: Fast Nmap Scan

### Objective

To perform a fast port scan against the target machine and identify accessible TCP ports.

### Command Used

```bash
nmap -F 192.168.56.105
```

### Results

The scan successfully identified the target as active.

The scan covered 100 common TCP ports and returned the following summary:

| Result | Value |
|---|---|
| Target IP | 192.168.56.105 |
| Host Status | Up |
| Ports Scanned | 100 |
| Open Ports | 18 |
| Closed Ports | 82 |

Several services were identified, including FTP, SSH, Telnet, SMTP, DNS, HTTP, NetBIOS/SMB, NFS, MySQL, PostgreSQL and VNC.

### Analysis

The fast scan provided an overview of the target's exposed network services.

The presence of multiple open ports indicated that the target was running several network-accessible services. These services could be investigated further through service detection and enumeration.

The results also provided useful information for selecting ports for more detailed scans.

### Evidence

<img width="680" height="470" alt="image" src="https://github.com/user-attachments/assets/43bd97e0-f445-48a0-a821-c1858b59b295" />

---

## Challenge 5: TTL OS Fingerprinting

### Objective

To examine the Time To Live (TTL) value returned by the target machine and use it as an indication of its operating system.

### Command Used

**Windows Command Prompt:**

```cmd
ping -n 4 192.168.56.105
```

### Results

The command successfully received four replies from the target machine.

| Observation | Result |
|---|---|
| Target IP | 192.168.56.105 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| TTL Value | 64 |

### Analysis

The TTL value represents the remaining lifetime of a packet as it travels through a network.

Common default TTL values include:

- Linux/Unix: 64
- Windows: 128
- Some network devices: 255

The observed TTL value of 64 suggests that the target is likely running a Linux or Unix-based operating system.

However, TTL-based operating system identification is only an estimation. The value may change as packets pass through routers or other network devices.

### Evidence

<img width="540" height="285" alt="image" src="https://github.com/user-attachments/assets/1c1294f7-6828-4584-a1ff-873507e3da31" />

## Challenge 9: FTP Banner Grabbing

### Objective

To retrieve the FTP service banner from the target machine and identify the FTP server software and version.

### Command Used

```cmd
telnet 192.168.56.105 21
```

### Results

The connection to TCP port 21 was successful.

The target returned the following banner:

```text
220 (vsFTPd 2.3.4)
```

The FTP service was identified as:

| Information | Result |
|---|---|
| Service | FTP |
| Port | 21/TCP |
| Software | vsFTPd |
| Version | 2.3.4 |

### Analysis

Banner grabbing is a technique used to retrieve information about a service running on a target machine.

The FTP banner revealed that the target was running vsFTPd version 2.3.4.

This information can help security assessors identify outdated software and investigate whether the service requires further security assessment.

### Evidence

<img width="518" height="211" alt="image" src="https://github.com/user-attachments/assets/af5393ad-7bed-49d1-a1a0-b1a86db0f840" />

---

## Challenge 10: Anonymous FTP Login

### Objective

To determine whether the target FTP service allows users to log in anonymously without providing a registered account.

### Command Used

```cmd
ftp 192.168.56.105
```

### Steps Performed

1. Connected to the target FTP server.
2. Entered `anonymous` as the username.
3. Submitted a blank password.
4. Used FTP commands to inspect the accessible directory.

Commands used after logging in:

```ftp
dir
pwd
ls -la
```

### Results

The FTP server accepted the anonymous login and returned:

```text
230 Login successful.
```
<img width="402" height="227" alt="image" src="https://github.com/user-attachments/assets/8468e686-5f38-4f8a-86e5-19dfdc5afa60" />

The working directory was:

```text
/
```
<img width="572" height="468" alt="image" src="https://github.com/user-attachments/assets/f34b42a7-0116-4535-a991-c4b0fa61ae4e" />

The directory listing showed only:

```text
.
..
```

No additional files or directories were visible in the inspected location.

### Analysis

The successful anonymous login indicates that the FTP server permits access without requiring a registered user account.

Although no additional files were visible in the inspected directory, anonymous access may still introduce security risks depending on the permissions and resources available to unauthenticated users.

This configuration should be reviewed to ensure that sensitive files cannot be accessed or modified by unauthorized users.

## Challenge 11: SMB NSE Enumeration

### Objective

To identify operating system and SMB-related information using Nmap's SMB NSE scripts.

### Commands Used

**SMB OS Discovery:**

```cmd
nmap --script smb-os-discovery -p445 192.168.56.105
```
<img width="1023" height="436" alt="image" src="https://github.com/user-attachments/assets/f9bb979b-21e8-4ea2-ae68-b5a1b2365830" />

**SMB User Enumeration:**

```cmd
nmap --script smb-enum-users -p445 192.168.56.105
```
<img width="1013" height="267" alt="image" src="https://github.com/user-attachments/assets/41052292-d431-4a06-97ff-7b13ae9b5239" />

### Results

The SMB OS discovery script returned the following information:

| Information | Result |
|---|---|
| Hostname | METASPLOITABLE |
| Computer Name | metasploitable |
| Domain | localdomain |
| Fully Qualified Domain Name | metasploitable.localdomain |
| Operating System | Unix |
| SMB Software | Samba 3.0.20-Debian |
| Port | 445/TCP |
| MAC Address | 08:00:27:91:7E:1C |

The SMB user enumeration script identified the host and confirmed that port 445 was open. However, it did not return any user accounts.

### Analysis

The SMB OS discovery script successfully identified the target's Samba implementation and additional system information.

Samba provides file and printer-sharing functionality between systems using SMB protocols.

The identified Samba version provides useful information for further security assessment. The lack of user results from the `smb-enum-users` script 
does not prove that no user accounts exist; it only indicates that this particular script did not retrieve any accounts.

## Challenge 12: Enum4linux Enumeration

### Objective

To perform detailed SMB and NetBIOS enumeration using Enum4linux and retrieve information about the target's users, shares, workgroup and password policy.

### Command Used

```bash
enum4linux -a 192.168.56.105
```

### Results

The command successfully retrieved several categories of information from the target.

### A. Workgroup Information

The target was identified as belonging to:
<img width="701" height="825" alt="image" src="https://github.com/user-attachments/assets/ef829310-0fb3-4681-9e6a-384732108a3b" />
<img width="705" height="817" alt="image" src="https://github.com/user-attachments/assets/df3de49c-50bf-4990-9953-885ed4679b34" />
<img width="707" height="826" alt="image" src="https://github.com/user-attachments/assets/b3a6d7dc-81a9-42d9-9ada-ea0d936b010a" />
<img width="690" height="836" alt="image" src="https://github.com/user-attachments/assets/21f1db01-0708-4d02-9e5e-ed41deb5a025" />
<img width="915" height="797" alt="image" src="https://github.com/user-attachments/assets/159533c6-22c6-44e3-bd45-102b6417a15e" />

```text
WORKGROUP
```

### B. NetBIOS Information

The enumeration returned the following NetBIOS entries:

| Name | Type | Description |
|---|---|---|
| METASPLOITABLE | `<00>` | Workstation Service |
| METASPLOITABLE | `<03>` | Messenger Service |
| METASPLOITABLE | `<20>` | File Server Service |
| WORKGROUP | `<00>` | Workgroup Name |
| WORKGROUP | `<1D>` | Master Browser |
| WORKGROUP | `<1E>` | Browser Service Elections |

### C. Null Session

The target allowed a null session using an empty username and password.

This means that certain SMB enumeration information could be retrieved without providing valid login credentials.

### D. User Enumeration

The following 35 user accounts were identified:

```text
games
nobody
bind
proxy
syslog
user
www-data
root
news
postgres
bin
mail
distccd
proftpd
dhcp
daemon
sshd
man
lp
mysql
gnats
libuuid
backup
msfadmin
telnetd
sys
klog
postfix
service
list
irc
ftp
tomcat55
sync
uucp
```

### E. SMB Share Enumeration

The following SMB shares were identified:

| Share Name | Type |
|---|---|
| print$ | Disk |
| tmp | Disk |
| opt | Disk |
| IPC$ | IPC |
| ADMIN$ | IPC |

The share mapping results indicated:

- `tmp`: Mapping and directory listing were successful.
- `print$`: Access was denied.
- `opt`: Access was denied.
- `ADMIN$`: Access was denied.
- `IPC$`: No usable directory listing was obtained.

### F. Password Policy

The enumeration returned password policy information, including:

| Policy | Result |
|---|---|
| Minimum Password Length | 5 characters |
| Password History | None reported |
| Maximum Password Age | Not set |
| Password Complexity | Disabled |
| Account Lockout Threshold | None reported |
| Reset Counter | 30 minutes |
| Lockout Duration | 30 minutes |

Some password policy information returned by different RPC queries was inconsistent, including the reported minimum password length. Therefore, the results should be treated as enumeration findings rather than a fully verified configuration.

### Analysis

Enum4linux provided significantly more information than the previous SMB NSE user enumeration attempt.

The tool successfully identified 35 user accounts, multiple SMB shares, workgroup information and password policy details.

The ability to establish a null session is particularly important because it allows an unauthenticated user to retrieve certain information from the target.

The results demonstrate how SMB enumeration can expose information that may help an attacker understand the target's internal structure and identify potential security weaknesses.


## Challenge 16: Nmap Version Detection

### Objective

To identify the software and version information of services running on the target machine using Nmap service detection.

### Command Used

A targeted service detection scan was performed against selected ports:

```bash
nmap -sV -T4 -p21,22,23,25,80,139,445,3306,5432,8180 192.168.56.105
```

### Results

The scan successfully identified the following services:

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 2.3.4 |
| 22/tcp | Open | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23/tcp | Open | Telnet | Linux telnetd |
| 25/tcp | Open | SMTP | Postfix smtpd |
| 80/tcp | Open | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | Open | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 445/tcp | Open | NetBIOS-SSN | Samba smbd 3.X - 4.X |
| 3306/tcp | Open | MySQL | MySQL 5.0.51a-3ubuntu5 |
| 5432/tcp | Open | PostgreSQL | PostgreSQL 8.3.0 - 8.3.7 |
| 8180/tcp | Open | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

Additional service information identified the host as:

```text
metasploitable.localdomain
```

The operating system family was reported as Unix/Linux.

### Analysis

Nmap version detection successfully identified multiple services and their software versions.

The results revealed several services running on the target, including FTP, SSH, Telnet, HTTP, SMB and database services.

Identifying software versions is important because outdated or vulnerable software may expose a system to known security weaknesses.

The initial broader version detection attempts took longer than expected, so a targeted scan was used to obtain results from selected ports.

### Evidence

<img width="1008" height="461" alt="image" src="https://github.com/user-attachments/assets/e1ce771e-2899-4ca6-9498-8ff265e8f889" />
---

## Challenge 17: Nmap OS Detection

### Objective

To identify the target operating system using Nmap's operating system detection functionality.

### Command Used

```cmd
nmap -n -O -sV -T4 --osscan-guess 192.168.56.105
```

### Results

The scan successfully identified the target as active and returned information about its open ports and possible operating system.

The scan identified the following open services:

| Port | Service | Detected Software |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 111 | RPC | rpcbind 2 |
| 139 | SMB | Samba smbd 3.X - 4.X |
| 445 | SMB | Samba smbd 3.X - 4.X |
| 512 | Remote Execution | netkit-rsh rexecd |
| 513 | Remote Login | rlogind |
| 514 | Remote Shell | Netkit rshd |
| 1099 | Java RMI | GNU Classpath grmiregistry |
| 1524 | Bindshell | Metasploitable root shell |
| 2049 | NFS | NFS 2-4 |
| 2121 | FTP | ccproxy-ftp? |
| 3306 | MySQL | MySQL 5.0.51a-3ubuntu5 |
| 5432 | PostgreSQL | PostgreSQL 8.3.0 - 8.3.7 |
| 5900 | VNC | VNC 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP13 | Apache Jserv 1.3 |
| 8180 | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

The scan also returned the following operating system guesses:

```text
Linux 2.6.9 - 2.6.33 (97%)
```

Other Linux kernel versions and embedded device operating systems were also suggested with lower confidence levels.

However, Nmap returned:

```text
No exact OS matches for host
```

The MAC address was identified as:

```text
08:00:27:91:7E:1C
```

The MAC address indicated an Oracle VirtualBox virtual network interface.

### Analysis

The OS detection scan provided several possible operating system fingerprints.

The strongest guess suggested a Linux kernel within the 2.6.9 to 2.6.33 range, with a confidence level of 97%.

However, Nmap did not identify an exact operating system match. Therefore, the result should be interpreted as a strong Linux-based OS estimate rather than a confirmed operating system version.

The scan also revealed a large number of open services, providing further information about the target's exposed network attack surface.

### Evidence

<img width="1017" height="78" alt="image" src="https://github.com/user-attachments/assets/8c5307ee-08af-4ed6-b4a8-bfb723a0078e" />

---

## Challenge 19: RPC Enumeration

### Objective

To identify Remote Procedure Call (RPC) services running on the target machine and retrieve their associated program numbers, versions and ports.

### Command Used

```bash
rpcinfo -p 192.168.56.105
```

### Results

The command successfully retrieved the RPC service information from the target.

The following services were identified:

| Program Number | Version | Protocol | Port | Service |
|---|---|---|---|---|
| 100000 | 2 | TCP/UDP | 111 | Portmapper |
| 100024 | 1 | UDP | 44871 | Status |
| 100024 | 1 | TCP | 43881 | Status |
| 100003 | 2, 3, 4 | UDP/TCP | 2049 | NFS |
| 100021 | 1, 3, 4 | UDP | 45243 | Nlockmgr |
| 100021 | 1, 3, 4 | TCP | 56397 | Nlockmgr |
| 100005 | 1, 2, 3 | UDP | 54814 | Mountd |
| 100005 | 1, 2, 3 | TCP | 32903 | Mountd |

The enumeration identified five RPC service types:

1. Portmapper
2. Status
3. Network File System (NFS)
4. Network Lock Manager (Nlockmgr)
5. Mountd

### Analysis

RPC enumeration allows an assessor to identify services that use Remote Procedure Call communication.

The results showed that the target was running several RPC-related services, including NFS and Mountd.

These services may expose additional information about shared network resources and remote file system functionality.

Identifying RPC services and their ports helps an assessor understand which remote services are available and may require further security evaluation.

### Evidence

<img width="345" height="416" alt="image" src="https://github.com/user-attachments/assets/62f7f358-2944-4ccc-9ad7-2046cbee9fe3" />


---

# 7. Challenges Not Completed Successfully

Two challenges were attempted but could not be completed successfully.

## Challenge 3: DNS Enumeration

### Objective

To retrieve DNS-related information from the target machine.

### Result
<img width="1085" height="192" alt="image" src="https://github.com/user-attachments/assets/d47b4a01-6586-44d8-9259-3343f0724143" />

The DNS enumeration attempt was unsuccessful due to DNS-related issues during the activity.

The challenge did not produce the expected DNS enumeration results.

### Analysis

DNS enumeration depends on the availability and configuration of DNS services.

Although the target had a DNS service identified during the OS detection scan, the attempted DNS enumeration did not successfully retrieve the expected information.

Therefore, this challenge was recorded as unsuccessful rather than reporting unverified DNS findings.

## Challenge 4: SNMP Enumeration

### Objective

To retrieve system information from the target using SNMPwalk.

### Command Attempted

```bash
snmpwalk -v1 -c public 192.168.56.105 1.3.6.1.2.1.1
```
<img width="510" height="126" alt="image" src="https://github.com/user-attachments/assets/df88244e-10f4-4f40-b0b0-c58c4e775010" />
<img width="755" height="262" alt="image" src="https://github.com/user-attachments/assets/2d6db221-d786-4011-8abc-c62a54cb5925" />

### Result

The command did not retrieve the expected SNMP system information.

The challenge was therefore recorded as unsuccessful.

### Analysis

SNMP enumeration depends on the target having an accessible SNMP service and accepting the requested community string and SNMP version.

The attempted command did not provide the expected system information, so no SNMP findings could be confirmed.

---

# 8. Summary of Completed Challenges

The following table summarises the challenges completed during the lab.

| Challenge | Enumeration Activity | Tool Used | Status |
|---|---|---|---|
| 1 | NetBIOS Enumeration | Nbtstat | Completed |
| 2 | Fast Nmap Scan | Nmap | Completed |
| 5 | TTL OS Fingerprinting | Ping | Completed |
| 9 | FTP Banner Grabbing | Telnet | Completed |
| 10 | Anonymous FTP Login | FTP Client | Completed |
| 11 | SMB NSE Enumeration | Nmap NSE | Completed |
| 12 | SMB and User Enumeration | Enum4linux | Completed |
| 16 | Version Detection | Nmap | Completed |
| 17 | OS Detection | Nmap | Completed |
| 19 | RPC Enumeration | RPCinfo | Completed |

**Total completed challenges: 10**

**Challenges attempted but unsuccessful: 2**

# 9. Overall Findings

The network enumeration activities revealed several important characteristics of the Metasploitable 2 target machine.

## 9.1 Network Services

The Nmap scans identified numerous open ports and services, including:

- FTP
- SSH
- Telnet
- SMTP
- DNS
- HTTP
- SMB
- RPC
- NFS
- MySQL
- PostgreSQL
- VNC
- IRC

The presence of multiple network-accessible services increased the target's exposed attack surface.

## 9.2 Operating System Information

TTL analysis returned a value of 64, suggesting a Linux or Unix-based operating system.

Nmap OS detection also suggested a Linux kernel version within the 2.6.9 to 2.6.33 range, although no exact operating system match was identified.

## 9.3 FTP Configuration

The FTP service was identified as vsFTPd 2.3.4.

Anonymous FTP login was successful, demonstrating that the service allowed access without a registered username and password.

## 9.4 SMB Information Exposure

SMB enumeration revealed:

- The target hostname and workgroup.
- Samba version information.
- 35 user accounts.
- Five SMB shares.
- Null session access.
- Password policy information.

These findings demonstrate how SMB enumeration can expose useful information about a target system.

## 9.5 RPC Services

RPC enumeration identified several services, including Portmapper, Status, NFS, Nlockmgr and Mountd.

These services provide additional information about the target's remote communication and file-sharing capabilities.

## 9.6 Security Observations

Based on the enumeration results, the following security concerns were identified:

| Finding | Potential Security Concern |
|---|---|
| Multiple open ports | Increased attack surface |
| Outdated service versions | Potential exposure to known vulnerabilities |
| Anonymous FTP access | Unauthenticated access to FTP resources |
| SMB null session | Information disclosure |
| User account enumeration | Exposure of account names |
| Multiple SMB shares | Potential exposure of shared resources |
| RPC and NFS services | Additional remote service exposure |
| Telnet service | Insecure remote communication if used without protection |

These observations indicate areas that should be investigated further during a security assessment. Enumeration results alone do not confirm that every identified service is exploitable.

# 10. Conclusion

This lab successfully demonstrated how network enumeration can be used to gather information about a target system.

Using Windows 11 and Kali Linux, a total of 10 enumeration challenges were completed against Metasploitable 2.

The activities included NetBIOS enumeration, fast port scanning, TTL-based operating system fingerprinting, FTP banner grabbing, anonymous FTP login, SMB enumeration, user and share discovery, service version detection, OS detection and RPC enumeration.

The results revealed multiple open network services, outdated software versions, anonymous FTP access, SMB information disclosure and several RPC services.

Although the DNS and SNMP challenges were not completed successfully, the remaining challenges provided sufficient information to understand the target's network configuration and exposed services.

Overall, the lab improved practical understanding of network enumeration tools and techniques, as well as the importance of identifying exposed services and potential security weaknesses during a cybersecurity assessment.

# 11. References

The following tools and documentation were used as references throughout the lab:

1. Nmap – Network exploration and security auditing tool.
2. Nmap Scripting Engine (NSE) – Scripts for service and vulnerability-related enumeration.
3. Enum4linux – SMB and NetBIOS enumeration utility.
4. RPCinfo – RPC service information utility.
5. Microsoft Windows Command-Line Documentation – Nbtstat, Ping, FTP and Telnet utilities.
6. Metasploitable 2 – Intentionally vulnerable virtual machine used for security training.
7. Oracle VirtualBox – Virtualization platform used to configure the lab environment.
