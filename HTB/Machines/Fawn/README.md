<!-- repo-nav-marker -->
<p align="center"><a href="../"><b>← Machines</b></a> · <a href="../../"><b>HTB Hub</b></a> · <a href="../../../"><b>Repository Home</b></a></p>

<div align="center">
  
  # HTB Fawn — Starting Point Write-up


<p align="center">
  <img src="./Fawn!.png" width="450" alt="HTB Fawn completed lab screenshot">
</p>

![Hack The Box](https://img.shields.io/badge/Hack%20The%20Box-Starting%20Point-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-FTP%20Enumeration-orange?style=for-the-badge)

**A beginner-friendly lab about network scanning, FTP enumeration, and anonymous authentication.**

</div>

---

## 1. Machine Information

| Item | Details |
|---|---|
| Machine | Fawn |
| Platform | Hack The Box |
| Category | Starting Point |
| Difficulty | Very Easy |
| Operating System | Linux |
| Main Service | FTP |
| Open Port | `21/tcp` |

> **Purpose:** This write-up explains the steps, commands, findings, security risks, and defensive lessons from the Fawn lab. Run these steps only in the authorised Hack The Box environment.

## 2. Lab Setup

### Requirements

- A Hack The Box account and an active Fawn target.
- Kali Linux or HTB Pwnbox.
- An active HTB VPN connection if using your own machine.
- Nmap and an FTP client.

Start the Fawn machine and copy the target IP address shown by HTB.

Set the target IP in a shell variable:

```bash
export TARGET=10.10.10.10
```

Replace `10.10.10.10` with the actual IP address provided by HTB.

### Check the VPN connection

```bash
ip a
```

Look for the `tun0` interface when using the HTB VPN.

Test target connectivity:

```bash
ping -c 4 "$TARGET"
```

**What this does:**

- `ping` sends network packets to the target.
- `-c 4` sends four requests and stops.
- Replies usually indicate that the target is reachable.
- No reply does not always mean the target is offline.

## 3. Enumeration

Enumeration is the process of collecting information about a target before attempting access.

### Scan the target with Nmap

```bash
nmap -sV "$TARGET"
```

**Command explanation:**

| Part | Meaning |
|---|---|
| `nmap` | Starts the Network Mapper tool. |
| `-sV` | Attempts to identify service names and versions. |
| `"$TARGET"` | Target IP stored in the variable. |

### Finding

The Fawn lab exposes the following important service:

| Port | Protocol | State | Service |
|---|---|---|---|
| 21 | TCP | Open | FTP |

**Why is this important?**

Port `21/tcp` is commonly used by FTP (File Transfer Protocol). FTP is used to transfer files between computers over a network.

Identifying this open port tells us that the FTP service should be investigated further.

## 4. Understanding FTP

FTP stands for **File Transfer Protocol**.

It allows users to upload and download files between a client and a server.

Important security points:

- Traditional FTP does not encrypt login credentials.
- Files transferred through standard FTP may travel without encryption.
- Anonymous FTP access can expose files to unauthorised users if configured incorrectly.
- Secure alternatives include SFTP and FTPS.

### Connect to the FTP service

```bash
ftp "$TARGET"
```

This command starts an FTP client and attempts to connect to the target server.

The server may display a username prompt.

## 5. Initial Access — Anonymous FTP

The Fawn lab demonstrates an FTP server that allows anonymous authentication.

At the FTP login prompt, enter:

```text
Name: anonymous
Password: [press Enter]
```

**What is Anonymous FTP?**

Anonymous FTP allows users to access an FTP server without having a normal registered account.

It is sometimes used for public file downloads, but permissions must be configured carefully.

### Successful login

After successful authentication, the FTP client provides an FTP prompt:

```text
ftp>
```

This indicates that the FTP session has been established.

### Explore available files

Use the following FTP commands:

```bash
ls
```

**Explanation:**

- `ls` lists files and directories available through the FTP server.
- It helps identify files that may be accessible to the current user.

## 6. Explore the FTP Server and Find the Flag

The next step is to download the available flag file from the FTP server.

### Download the flag

```bash
get flag.txt
```

**What does this command do?**

- `get` downloads a file from the FTP server.
- `flag.txt` is the filename to download.

After downloading, exit the FTP session:

```bash
bye
```

### Read the downloaded file

Back in the Kali Linux terminal:

```bash
cat flag.txt
```

`cat` displays the contents of the downloaded text file.

Submit the retrieved flag through the Hack The Box machine page.

> **Flag safety:** Do not publish the actual flag in a public repository, screenshot, or video. Use `[FLAG REDACTED]` when documenting the result.

## 7. Vulnerability Analysis

### Main issue: Anonymous FTP Access

The main security weakness demonstrated by Fawn is the availability of anonymous FTP authentication.

| Security detail | Explanation |
|---|---|
| Weakness | Anonymous FTP access is enabled. |
| Affected service | FTP |
| Default port | `21/tcp` |
| Security category | Security Misconfiguration |
| Potential impact | Unauthorised access to exposed files. |
| Lab result | Retrieved the flag through FTP access. |

### Why is this dangerous?

If an FTP server allows anonymous access without proper restrictions, unauthorised users may be able to access sensitive files.

Depending on the server configuration, this could expose confidential information or allow unwanted file uploads.

**Important:** Anonymous FTP is not automatically a vulnerability. The actual risk depends on the files exposed and the permissions configured on the server.

## 8. How to Fix the Weakness

A system administrator can reduce these risks by applying the following security controls:

1. Disable anonymous FTP access if it is not required.
2. Use SFTP or FTPS for secure file transfers.
3. Configure appropriate file and directory permissions.
4. Restrict access to authorised users.
5. Prevent unauthorised file uploads.
6. Restrict FTP access using firewall rules.
7. Monitor FTP login attempts and review server logs.

**Recommended approach:** Use SFTP with SSH instead of traditional unencrypted FTP whenever possible.

## 9. Attack Flow

```mermaid
flowchart TD
    A["Start HTB Fawn Lab"] --> B["Connect to HTB Network"]
    B --> C["Check Target Connectivity"]
    C --> D["Scan with Nmap"]
    D --> E["Find TCP Port 21"]
    E --> F["Identify FTP Service"]
    F --> G["Connect to FTP Server"]
    G --> H["Test Anonymous Authentication"]
    H --> I["Explore Available Files"]
    I --> J["Download flag.txt"]
    J --> K["Read the Downloaded Flag"]
    K --> L["Submit Flag to HTB"]
```

## 10. Key Lessons Learned

By completing this machine, I practised:

- Checking network connectivity using `ping`.
- Identifying open ports using Nmap.
- Detecting running services using Nmap service detection.
- Understanding the FTP protocol.
- Connecting to an FTP server using the command-line client.
- Understanding anonymous FTP authentication.
- Listing and downloading files from an FTP server.
- Recognising the security risks of exposed FTP services.
- Understanding why secure file transfer protocols are important.

<div align="center">

**Completed as part of my hands-on cybersecurity learning journey.**

*Learn • Practise • Document • Improve*

</div>

---

<p align="center"><a href="../">← Back to Machines Index</a></p>
