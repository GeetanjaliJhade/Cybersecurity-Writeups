# TryHackMe — JPGChat

**Room:** [JPGChat](https://tryhackme.com/room/jpgchat)  
**Platform:** TryHackMe   
**Category:** CTF  
**Focus:** Enumeration, OS Command Injection, Reverse Shell, Linux Privilege Escalation

**Medium Walkthrough for More Detailed Version Along With My Thought Process:** [TryHackMe JPGChat: CTF Walkthrough — From Command Injection to Root](https://medium.com/@Geetanjalijhade/tryhackme-jpgchat-ctf-walkthrough-from-command-injection-to-root-9f4ff0071d45)

---

## Overview

JPGChat is TryHackMe CTF Challange that involves exploiting a vulnerable chat application to gain initial access and escalating privileges to obtain root access.

![Banner](../POCs/BannerJPGChat.png)
## Enumeration

An Nmap scan revealed two open ports:

![nmap scan](../POCs/JPGChatnmap.png)

Connecting to port 3000 using Netcat revealed a message pointing towards the application's source code on GitHub.

![nc](../POCs/FirstncJPGChat.png)

After locating and examining the source code, I identified a vulnerable function that passed user-controlled input directly into `os.system()`.

![source_code](../POCs/scjpgchat.png)

The application used `os.system()` to execute shell commands containing user-controlled input.

Since the input was not properly sanitised, it was possible to inject additional commands through the report submission functionality.

## 2. Initial Access

I tried again to connect through Netcat but it refused, turns out the ports were closed suddenly.

![closedconn](../POCs/closedconnjpgchat.png)

I terminated the machine and then checked again and now ports were opened. So I continued from here.

![open](../POCs/openconnjpgchat.png)

I crafted a reverse shell payload and submitted it through the chat application.

**Vulnerability:** OS Command Injection

![payload](../POCs/

I had already started a Netcat listener on port 8888, but initially, no connection appeared.

[Insert screenshot of the listener waiting for a connection here.]

After checking the payload, I realised I had entered the target machine's IP instead of my Kali machine's IP.

[Insert screenshot showing the incorrect IP here.]

I corrected the IP address and submitted the payload again.

[Insert screenshot showing the corrected payload here.]

This time, the reverse shell connected successfully.



## 3. Shell Stabilisation

The initial reverse shell provided a basic Netcat connection. I stabilised it using Python's PTY module and terminal settings to get a more functional interactive shell.

[Insert shell stabilisation screenshots here, in the same order as the Medium walkthrough.]

## 4. User Flag

After gaining access as `wes`, I enumerated the system and retrieved the user flag from:

`/home/wes/user.txt`

[Insert user flag screenshot here.]

## 5. Privilege Escalation — Python Module Hijacking

I checked the user's sudo permissions using:

```bash
sudo -l
```

The output revealed two important details:

- The user could execute `/opt/development/test_module.py` as root without a password.
- `PYTHONPATH` was preserved through the sudo configuration.

[Insert sudo permissions screenshot here.]

The permitted Python script imported a module named `compare`.

[Insert test_module.py screenshot here.]

Python uses `PYTHONPATH` to determine additional directories to search when importing modules. Since I could create files in `/tmp`, I created my own `compare.py` module there.

[Insert directory permissions and custom module screenshots here.]

The module used `os.execl()` to launch:

```bash
/bin/bash -p
```

Bash's privileged mode helps preserve elevated privileges.

I then executed the permitted Python script with `PYTHONPATH` pointing to `/tmp`.

```bash
sudo PYTHONPATH=/tmp /usr/bin/python3 /opt/development/test_module.py
```



This caused Python to load my custom module, allowing me to obtain a root shell.

[Insert root shell screenshot here.]

## 6. Root Flag

After obtaining root access, I retrieved the root flag from:

`/root/root.txt`

[Insert root flag screenshot here.]

---

## Vulnerabilities Identified

| Vulnerability               | Impact                                          |
| --------------------------- | ----------------------------------------------- |
| OS Command Injection        | Initial access as `wes`                         |
| Python Module Hijacking     | Privilege escalation to root                    |
| Insecure sudo configuration | Allowed privileged execution of a Python script |

## Key Takeaways

- Inspect application source code when it is available.
- Never pass unsanitised user input directly to shell commands.
- Review sudo permissions carefully.
- Understand how Python resolves imported modules.
- Be cautious when preserving environment variables such as `PYTHONPATH` through sudo.

---

## References

- [TryHackMe — JPGChat](https://tryhackme.com/room/jpgchat)
- [Full Medium Walkthrough](https://medium.com/@Geetanjalijhade/tryhackme-jpgchat-ctf-walkthrough-from-command-injection-to-root-9f4ff0071d45)
