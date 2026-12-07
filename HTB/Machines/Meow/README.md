<div align="center">

# HTB Meow — Starting Point Write-up

![Hack The Box](https://img.shields.io/badge/Hack%20The%20Box-Starting%20Point-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Network%20Enumeration-orange?style=for-the-badge)

**A beginner-friendly lab about network scanning, Telnet, and insecure authentication.**

</div>

---

## 1. Machine Information

| Item | Details |
|---|---|
| Machine | Meow |
| Platform | Hack The Box |
| Category | Starting Point |
| Difficulty | Very Easy |
| Operating System | Linux |
| Main Service | Telnet |
| Open Port | `23/tcp` |

> **Purpose:** This write-up explains the steps, commands, findings, security risk, and defensive lessons from the Meow lab. Run these steps only in the authorised Hack The Box lab.

## 2. Lab Setup

### Requirements

- A Hack The Box account and an active Meow target.
- Kali Linux, or HTB Pwnbox.
- An active HTB VPN connection if you use your own machine.
- Nmap and a Telnet client.

Start the Meow machine and copy the target IP address shown by HTB. The IP address can change each time the machine is started.

Set the target IP in a shell variable:

```bash
export TARGET=10.10.10.10
```

Replace `10.10.10.10` with the IP address shown on your HTB page.

### Check the VPN connection

```bash
ip a
```

Look for the `tun0` interface when using the HTB VPN.

Test whether the target can be reached:

```bash
ping -c 4 "$TARGET"
```

**What this does:**

- `ping` sends small network packets to the target.
- `-c 4` sends four requests and then stops.
- Replies usually show that the target is reachable.
- No reply does not always mean the target is offline; a firewall may block ping.

## 3. Enumeration

Enumeration means collecting information about a target before trying to access it. The goal is to identify open ports and the services running on them.

### Scan the target with Nmap

```bash
nmap -sV "$TARGET"
```

**Command explanation:**

| Part | Meaning |
|---|---|
| `nmap` | Starts the Network Mapper tool. |
| `-sV` | Tries to identify service names and versions. |
| `"$TARGET"` | The target IP stored in the variable. |

### Finding

The Meow lab is expected to show this important result:

| Port | Protocol | State | Service |
|---|---|---|---|
| 23 | TCP | Open | Telnet |

**Why is this important?**

Port `23/tcp` is commonly used by Telnet. Telnet allows a user to connect to another computer through a terminal. Finding an open port does not prove that it is vulnerable. It tells us which service we should investigate next.

## 4. Understanding Telnet

Telnet is an old remote-login protocol.

Important security points:

- Telnet does not encrypt the session.
- Login details and data can travel across the network in readable form.
- Anyone who can capture that traffic may be able to read it.
- SSH is the recommended secure alternative for remote terminal access.

### Connect to the Telnet service

```bash
telnet "$TARGET" 23
```

The target should display a login prompt.

**What this command does:**

- `telnet` starts a Telnet client.
- `"$TARGET"` is the target IP address.
- `23` selects TCP port 23.

## 5. Initial Access

The Meow lab demonstrates an insecure account configuration. The root account can be accessed without a password in this lab.

At the login prompt, enter:

```text
login: root
Password: [press Enter without typing a password]
```

Do not confuse this lab configuration with a secure or normal Linux setup. A root account without a password is a serious security weakness.

### Confirm the current user

After a successful login:

```bash
whoami
```

Expected result:

```text
root
```

**Explanation:** `whoami` prints the username of the account running the current shell. Seeing `root` confirms that the session has root-level privileges.

## 6. Explore the System and Find the Flag

List files in the current directory:

```bash
ls -la
```

**Command explanation:**

- `ls` lists files and directories.
- `-l` shows details such as permissions, owner, and file size.
- `-a` also shows hidden files.

In the Meow lab, look for the flag file:

```bash
cat flag.txt
```

`cat` displays the contents of a text file. Submit the flag through the Hack The Box machine page.

> **Flag safety:** Do not publish the actual flag in a public repository, screenshot, or video. A short note such as `[FLAG REDACTED]` is enough for documentation.

## 7. Vulnerability Analysis

### Main issue: Insecure authentication configuration

The main weakness demonstrated by Meow is that a privileged account can be accessed with a blank password.

| Security detail | Explanation |
|---|---|
| Weakness | Root account accepts an empty password in the lab. |
| Affected access | Telnet remote login. |
| Security category | Security misconfiguration / weak authentication. |
| Impact | An unauthorised user may gain root-level access. |
| Result | Full control of the vulnerable lab machine. |

### Why is this dangerous?

The `root` account has the highest level of control on a Linux system. A person who gains root access may be able to read or change files, manage users, install software, and change system settings.

Telnet also sends session data without encryption. This creates an additional risk if an attacker can observe the network traffic.

**Important:** This is a configuration weakness demonstrated by the lab. Do not assign a CVE number unless a specific, verified CVE applies.

## 8. How to Fix the Weakness

A system administrator can reduce these risks by applying the following controls:

1. Disable Telnet when it is not required.
2. Use SSH for encrypted remote administration.
3. Set strong, unique passwords for all accounts.
4. Do not allow remote root login.
5. Use least-privilege accounts for normal administration.
6. Restrict remote access with firewall rules and trusted network controls.
7. Monitor login attempts and review system logs.

Example SSH server settings to review in `/etc/ssh/sshd_config`:

```text
PermitRootLogin no
```

After checking the configuration, reload or restart the SSH service using the correct command for the Linux distribution. Test access before closing an existing administrative session.

## 9. Attack Flow

```mermaid
flowchart TD
    A["Start HTB Meow lab"] --> B["Connect to HTB network"]
    B --> C["Check target connectivity"]
    C --> D["Scan with Nmap"]
    D --> E["Find TCP port 23"]
    E --> F["Identify Telnet service"]
    F --> G["Connect to Telnet"]
    G --> H["Test the lab's root login"]
    H --> I["Confirm access with whoami"]
    I --> J["Find and read flag.txt"]
    J --> K["Submit flag to HTB"]
```

## 10. Key Lessons Learned

By completing this machine, I practised:

- Checking network connectivity with `ping`.
- Finding open ports with Nmap.
- Identifying services with Nmap service detection.
- Understanding how Telnet remote access works.
- Recognising insecure authentication settings.
- Understanding the impact of root-level access.
- Finding a lab flag from the Linux terminal.
- Learning why SSH is safer than Telnet.

## 11. Screenshots

Add your own screenshots from your completed lab to the `images/` folder. Use these suggested filenames:

| Screenshot | Suggested filename |
|---|---|
| Nmap scan result | `images/nmap-scan.png` |
| Telnet login prompt | `images/telnet-login.png` |
| Successful root access (`whoami`) | `images/root-access.png` |
| Flag file discovery (hide the flag value) | `images/flag-discovery-redacted.png` |

When the screenshots are added, insert them like this:

```markdown
![Nmap scan result](images/nmap-scan.png)
```

Do not use screenshots from another person's write-up as if they were your own results.

## 12. References

- [Hack The Box — Meow](https://app.hackthebox.com/machines/Meow)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [OpenSSH Manual](https://man.openbsd.org/sshd_config)
- [Telnet — RFC 854](https://www.rfc-editor.org/rfc/rfc854)

---

<div align="center">

**Completed as part of my hands-on cybersecurity learning journey.**

*Learn • Practise • Document • Improve*

</div>

