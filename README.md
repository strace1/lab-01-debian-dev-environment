# Lab 01 – Headless Debian Development Environment

## Goal
Build a clean, secure, and reproducible Linux development environment using:
- VirtualBox
- Debian (headless)
- SSH + key-based authentication
- VS Code Remote-SSH
- Python virtual environments
- GitHub SSH authentication

This lab simulates a real-world remote development setup similar to cloud VMs or on-prem servers.

## Why this lab matters
This setup mirrors how engineers work with real remote servers (cloud VMs, bare metal, or on-prem systems):
no GUI access, secure SSH-only login, firewall hardening, and development done remotely via VS Code.

## Architecture Overview

Host (Windows)
- VS Code
    - Remote-SSH extension
- VirtualBox 
    - NAT networking with port forwarding
- Debian VM (Headless)
    - Non-root user with sudo
    - UFW firewall
    - OpenSSH (key-based auth)
    - Python virtual environment
    - GitHub access via SSH

## Verification / Proof

### SSH Access through Xshell client
```bash
[C:\~]$ ssh john22@localhost 2229

Host 'localhost' resolved to ::1.
Connecting to ::1:2229...
Host 'localhost' resolved to 127.0.0.1.
Connecting to 127.0.0.1:2229...
Connection established.
To escape to local shell, press 'Ctrl+Alt+]'.

Linux debian-vm 6.12.63+deb13-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.63-1 (2025-12-30) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Fri Jan 16 01:08:51 2026 from 10.0.2.2
john22@debian-vm:~$ 
```
Screenshot available in `screenshots/1-ssh-access.png`

### Firewall Status
```bash
john22@debian-vm:~$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
2229/tcp                   ALLOW       Anywhere                  
2229/tcp (v6)              ALLOW       Anywhere (v6)             

john22@debian-vm:~$ 
```
Screenshot available in `screenshots/2-firewall-status.png`

### Python Virtual Environment
```bash
john22@debian-vm:~$ cd project-1/
john22@debian-vm:~/project-1$ 
john22@debian-vm:~/project-1$ source venv/bin/activate
(venv) john22@debian-vm:~/project-1$ which python
/home/john22/project-1/venv/bin/python
(venv) john22@debian-vm:~/project-1$ python --version
Python 3.13.5
(venv) john22@debian-vm:~/project-1$ 
```
Screenshot available in `screenshots/3-python-venv.png`

### VS Code connected via Remote-SSH
Screenshot available in `screenshots/4-vscode-remote-ssh.png`

### GitHub SSH Connectivity
```bash
john22@debian-vm:~$ ssh -T git@github.com
Enter passphrase for key '/home/john22/.ssh/id_ed25519': 
Hi strace1! You've successfully authenticated, but GitHub does not provide shell access.
john22@debian-vm:~$ 
```
Screenshot available in `screenshots/5-github-ssh.png`

### Remote Python Execution
```bash
john22@debian-vm:~$ cd project-1/
john22@debian-vm:~/project-1$ source venv/bin/activate
(venv) john22@debian-vm:~/project-1$ nano hello.py
# hello.py
print("Remote Python environment works!")

(venv) john22@debian-vm:~/project-1$ python hello.py 
Remote Python environment works!
(venv) john22@debian-vm:~/project-1$ 
```
Screenshot available in `screenshots/6-remote-python-script.png`
