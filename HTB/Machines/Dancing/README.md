<!-- repo-nav-marker -->
<p align="center"><a href="../"><b>← Machines</b></a> · <a href="../../"><b>HTB Hub</b></a> · <a href="../../../"><b>Repository Home</b></a></p>

 <div align="center">

# HTB Dancing — Starting Point Write-up

<p align="center">
  <img src="./Screenshot%20.png" width="450" alt="HTB Dancing completed lab screenshot">
</p>

![Hack The Box](https://img.shields.io/badge/Hack%20The%20Box-Starting%20Point-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-SMB%20Enumeration-orange?style=for-the-badge)

**A beginner-friendly lab about network scanning, SMB enumeration, anonymous authentication, and file access.**

</div>

---

## 1. Machine Information

| Item | Details |
|---|---|
| Machine | Dancing |
| Platform | Hack The Box |
| Category | Starting Point |
| Difficulty | Very Easy |
| Operating System | Windows |
| Main Service | SMB |
| Open Port | `445/tcp` |
| Main Vulnerability | Anonymous SMB Share Access |

> **Purpose:** This write-up explains the steps, commands, findings, security risks, and defensive lessons from the Dancing lab. Run these steps only in the authorised Hack The Box environment.

## 2. Lab Setup

### Requirements

- A Hack The Box account and an active Dancing target.
- Kali Linux or HTB Pwnbox.
- An active HTB VPN connection if using your own machine.
- Nmap and SMBClient.

Start the Dancing machine and copy the target IP address shown by HTB.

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
- No reply does not always mean that the target is offline.

## 3. Enumeration

Enumeration is the process of collecting information about a target before attempting access.

### Scan the target with Nmap

```bash
nmap -sV "$TARGET"
```

For a complete TCP port scan, we can also use:

```bash
nmap -sV -sC -p- "$TARGET"
```

**Command explanation:**

| Part | Meaning |
|---|---|
| `nmap` | Starts the Network Mapper tool. |
| `-sV` | Attempts to identify service names and versions. |
| `-sC` | Runs default Nmap scripts. |
| `-p-` | Scans all TCP ports (1–65535). |
| `"$TARGET"` | Target IP stored in the variable. |

### Finding

The Dancing lab exposes the following important service:

| Port | Protocol | State | Service |
|---|---|---|---|
| 445 | TCP | Open | SMB |

**Why is this important?**

Port `445/tcp` is commonly used by SMB (Server Message Block).

SMB allows computers to share files, folders, printers, and other network resources.

Finding this open port tells us that the SMB service should be investigated further.

## 4. Understanding SMB

SMB stands for **Server Message Block**.

It is a network communication protocol that allows computers to share resources over a network.

Important SMB features:

- Share files and folders between computers.
- Access remote network directories.
- Share printers.
- Communicate with other network services.

### Important SMB Ports

| Port | Protocol | Purpose |
|---|---|---|
| 445 | TCP | Direct-hosted SMB |
| 139 | TCP | SMB over NetBIOS session service |
| 137 | UDP | NetBIOS Name Service |
| 138 | UDP | NetBIOS Datagram Service |

### What is an SMB Share?

An SMB share is a shared folder or resource available over a network.

Users can access these resources depending on the permissions configured by the administrator.

For example:

- `ADMIN$` – Administrative share.
- `C$` – Administrative share for the C: drive.
- `IPC$` – Inter-process communication share.
- `WorkShares` – Custom network share.

## 5. SMB Enumeration

The next step is to identify the available SMB shares on the target.

### List available SMB shares

```bash
smbclient -L //$TARGET -N
```

**Command explanation:**

| Part | Meaning |
|---|---|
| `smbclient` | SMB client utility. |
| `-L` | Lists available SMB shares. |
| `//$TARGET` | Target SMB server. |
| `-N` | Does not ask for a password. |

**Why use `-N`?**

The `-N` option allows us to attempt authentication without entering a password.

This helps us test whether the SMB server permits access without valid credentials.

### Finding

The target contains the following SMB shares:

| Share Name | Description |
|---|---|
| `ADMIN$` | Windows administrative share. |
| `C$` | Administrative share for the C: drive. |
| `IPC$` | Inter-process communication share. |
| `WorkShares` | Custom SMB share. |

The `WorkShares` share is the main share we need to investigate.

## 6. Initial Access — Anonymous SMB Authentication

Anonymous authentication allows a client to access a service without providing normal login credentials.

In this lab, we attempt to access the available shares without a password.

### Step 1 – Attempt to Access ADMIN$

```bash
smbclient //$TARGET/ADMIN$ -N
```

**Result:**

```text
NT_STATUS_ACCESS_DENIED
```

**Explanation:**

The server denied access because the connection does not have sufficient permissions.

### Step 2 – Attempt to Access C$

```bash
smbclient //$TARGET/C$ -N
```

**Result:**

Access is denied without the required credentials.

### Step 3 – Access WorkShares

Now we try the custom `WorkShares` share.

```bash
smbclient //$TARGET/WorkShares -N
```

**Result:**

```text
smb: \>
```

**Success!**

We successfully accessed the `WorkShares` directory without providing a password.

This indicates that the SMB share permits access without normal authentication credentials.

### What is Anonymous SMB Access?

Anonymous SMB access allows clients to access shared network resources without providing valid user credentials.

If an administrator incorrectly configures SMB permissions, unauthorised users may be able to access files and directories.

This is the main security misconfiguration demonstrated in the Dancing machine.

## 7. Explore the SMB Share and Find the Flag

After successfully connecting to the share, we can interact with remote directories using SMB commands.

### Display Available Commands

```bash
help
```

This displays the available commands inside the SMB shell.

### List Available Directories

```bash
ls
```

**Explanation:**

- `ls` lists files and directories inside the current SMB share.
- It helps identify available directories and files.

We discover two directories:

```text
Amy.J
James.P
```

### Explore Amy.J

```bash
cd Amy.J
ls
```

**Explanation:**

- `cd Amy.J` changes the current directory.
- `ls` displays the directory contents.

We discover a file named:

```text
worknotes.txt
```

### Download worknotes.txt

```bash
get worknotes.txt
```

**What does this command do?**

- `get` downloads a file from the remote SMB share.
- `worknotes.txt` is the filename to download.

The downloaded file is saved in the local directory from which we started `smbclient`.

### Explore James.P

Return to the main share directory:

```bash
cd ..
```

Open the `James.P` directory:

```bash
cd James.P
ls
```

We discover another file:

```text
flag.txt
```

### Download flag.txt

```bash
get flag.txt
```

The file is now downloaded to our Kali Linux machine.

### Exit the SMB Shell

```bash
exit
```

This closes the SMB client session.

## 8. Flag Discovery

After downloading the files, we can read them from our Kali Linux terminal.

### Read worknotes.txt

```bash
cat worknotes.txt
```

**Explanation:**

The `cat` command displays the contents of a text file.

The worknotes file contains information that may provide useful hints about other services or possible attack paths.

### Read flag.txt

```bash
cat flag.txt
```

The flag file contains the proof of successful access required by the Hack The Box platform.

Submit the retrieved flag through the Hack The Box machine page.

> **Flag safety:** Do not publish the actual flag in a public repository, screenshot, or video. Use `[FLAG REDACTED]` when documenting the result.

## 9. Vulnerability Analysis

### Main Issue: Anonymous SMB Share Access

The main security weakness demonstrated by Dancing is improper SMB share permissions.

The `WorkShares` directory allows access without normal login credentials.

| Security Detail | Explanation |
|---|---|
| Weakness | Anonymous SMB share access |
| Affected Service | SMB |
| Default Port | `445/tcp` |
| Security Category | Security Misconfiguration |
| Potential Impact | Unauthorised access to exposed files |
| Lab Result | Retrieved the flag through SMB access |

### Why Is This Dangerous?

If an SMB share allows unauthenticated access without proper restrictions, unauthorised users may be able to:

- Browse shared directories.
- Read confidential documents.
- Download sensitive files.
- Access information belonging to other users.
- Discover information useful for further attacks.

**Important:** Anonymous SMB access is not automatically a vulnerability in every environment. The actual risk depends on the permissions and information exposed through the share.

## 10. How to Fix the Weakness

A system administrator can reduce these risks by applying the following security controls:

1. Disable anonymous SMB access if it is not required.
2. Require proper authentication for shared folders.
3. Apply the Principle of Least Privilege.
4. Restrict access to sensitive directories.
5. Review SMB share permissions regularly.
6. Monitor unauthorised access attempts.
7. Restrict SMB traffic using firewall rules.
8. Avoid exposing SMB services directly to untrusted networks.

**Recommended approach:** Only authorised users should have access to network shares. Every SMB share should have properly configured authentication and permissions.

## 11. Attack Flow

```mermaid
flowchart TD
    A["Start HTB Dancing Lab"] --> B["Connect to HTB Network"]
    B --> C["Check Target Connectivity"]
    C --> D["Scan with Nmap"]
    D --> E["Find TCP Port 445"]
    E --> F["Identify SMB Service"]
    F --> G["Enumerate SMB Shares"]
    G --> H["Discover Available Shares"]
    H --> I["Test Anonymous Authentication"]
    I --> J["Access WorkShares"]
    J --> K["Explore Amy.J and James.P"]
    K --> L["Download flag.txt"]
    L --> M["Read the Downloaded Flag"]
    M --> N["Submit Flag to HTB"]
```

## 12. Key Lessons Learned

By completing this machine, I practised:

- Checking network connectivity using `ping`.
- Identifying open ports using Nmap.
- Detecting running services using Nmap service detection.
- Understanding the SMB protocol.
- Understanding the purpose of TCP port 445.
- Enumerating SMB shares using `smbclient`.
- Testing anonymous SMB authentication.
- Identifying incorrectly configured SMB permissions.
- Navigating remote SMB directories.
- Downloading files using the `get` command.
- Recognising the security risks of exposed SMB shares.
- Understanding why proper authentication and access control are important.

## 13. Important Commands Summary

| Command | Purpose |
|---|---|
| `ip a` | Display network interfaces. |
| `ping -c 4 "$TARGET"` | Test target connectivity. |
| `nmap -sV "$TARGET"` | Identify open ports and service versions. |
| `nmap -sV -sC -p- "$TARGET"` | Scan all TCP ports with default scripts and service detection. |
| `smbclient -L //$TARGET -N` | List available SMB shares. |
| `smbclient //$TARGET/WorkShares -N` | Connect to WorkShares without a password. |
| `help` | Display SMB commands. |
| `ls` | List remote files and directories. |
| `cd Amy.J` | Enter Amy.J directory. |
| `cd James.P` | Enter James.P directory. |
| `cd ..` | Return to the parent directory. |
| `get worknotes.txt` | Download worknotes.txt. |
| `get flag.txt` | Download flag.txt. |
| `exit` | Close the SMB session. |
| `cat flag.txt` | Read the downloaded flag. |



<div align="center">

**Completed as part of my hands-on cybersecurity learning journey.**

*Learn • Practise • Document • Improve*

</div>

---

<p align="center"><a href="../">← Back to Machines Index</a></p>
