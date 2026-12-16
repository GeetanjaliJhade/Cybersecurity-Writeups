# TryHackMe — JPGChat

**Room:** [JPGChat](https://tryhackme.com/room/jpgchat)  
**Platform:** TryHackMe   
**Category:** CTF  
**Focus:** Enumeration, OS Command Injection, Reverse Shell, Linux Privilege Escalation

**Medium Walkthrough for More Detailed Version Along With My Thought Process:** [TryHackMe JPGChat: CTF Walkthrough — From Command Injection to Root](https://medium.com/@Geetanjalijhade/tryhackme-jpgchat-ctf-walkthrough-from-command-injection-to-root-9f4ff0071d45)

---

## Overview

JPGChat is a Linux-based CTF challenge involving a vulnerable chat application. The objective is to gain initial access through an OS command injection vulnerability and escalate privileges to obtain root access.

## Enumeration

An Nmap scan revealed two open ports:

![nmap scan](TryHackMe/POCs/JPGChatnmap.png)

Connecting to port 3000 using Netcat revealed a message pointing towards the application's source code on GitHub.

After locating and examining the source code, I identified a vulnerable function that passed user-controlled input directly into `os.system()`.

## Initial Access — OS Command Injection

The application used user input inside a shell command without proper sanitisation.

This allowed additional commands to be injected through the report submission functionality.

I exploited this vulnerability to execute a reverse shell payload and obtain a shell as the user `wes`.

**Vulnerability:** OS Command Injection

## Shell Stabilisation

The initial reverse shell provided a basic Netcat connection. I stabilised it using Python's PTY module and terminal settings to get a more functional interactive shell.

## User Flag

After gaining access as `wes`, I enumerated the system and retrieved the user flag from:

`/home/wes/user.txt`

## Privilege Escalation — Python Module Hijacking

I checked the user's sudo permissions using:

```bash
sudo -l
```

The output revealed two important details:

- The user could execute `/opt/development/test_module.py` as root without a password.
- `PYTHONPATH` was preserved through the sudo configuration.

The permitted Python script imported a module named `compare`.

Since I could create files in `/tmp`, I created a malicious `compare.py` module there.

By setting `PYTHONPATH=/tmp`, I made Python load my module when executing the permitted script.

The module used `os.execl()` to launch:

```bash
/bin/bash -p
```

This allowed me to obtain a root shell.

**Vulnerability:** Python Module Hijacking through an insecure `PYTHONPATH` configuration and sudo permissions.

## Root Flag

After obtaining root access, I retrieved the root flag from:

`/root/root.txt`

---

## Vulnerabilities Identified

| Vulnerability | Impact |
|---|---|
| OS Command Injection | Initial access as `wes` |
| Python Module Hijacking | Privilege escalation to root |
| Insecure sudo configuration | Allowed privileged execution of a Python script |

## Key Takeaways

- Always inspect application source code when it is available.
- Never pass unsanitised user input directly to shell commands.
- Review sudo permissions carefully.
- Understand how Python resolves imported modules.
- Be cautious when preserving environment variables such as `PYTHONPATH` through sudo.

---

## References

- [TryHackMe — JPGChat](https://tryhackme.com/room/jpgchat)
- [Full Medium Walkthrough](https://medium.com/@Geetanjalijhade/tryhackme-jpgchat-ctf-walkthrough-from-command-injection-to-root-9f4ff0071d45)
