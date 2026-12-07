# Lab 02 · Port audit: what is listening on my laptop?

**Date:** 6 December 2026 · **Host:** my laptop · **Course:** Vol 1 Week 6 (ports and protocols)

## Three questions for every open port
1. **What is it?** (which program)
2. **Do I need it?**
3. **Who can reach it?** (only this laptop, my Wi-Fi, or the internet)

## Step 1: what is listening? (`ss`)
```text
$ sudo ss -tulnp        (columns trimmed)
udp  0.0.0.0:5353            avahi-daemon
udp  0.0.0.0:52795           python3 (pid 6720)
udp  192.168.8.23:3702       python3 (pid 6720)
udp  127.0.0.53%lo:53        systemd-resolve
udp  127.0.0.1:323           chronyd
tcp  127.0.0.53%lo:53        systemd-resolve
tcp  127.0.0.1:11434         ollama
tcp  127.0.0.1:631           cupsd
tcp  127.0.0.1:34303         code
```
**Key finding:** no TCP service is open to the network. Every TCP listener is on `127.0.0.x` (loopback), so only my own laptop can use them. The only things reachable from my Wi-Fi are UDP discovery services, and that made the unnamed `python3` process the one to investigate.

| Local address | Who can connect |
|---|---|
| `127.0.0.1`, `[::1]` | Only programs on this laptop |
| `0.0.0.0`, `[::]`, `*` | Anything that can reach the laptop |
| `192.168.8.23` | Devices on my home network |

## Step 2: what is the unknown process? (`ps`)
```text
$ ps -fp 6720
UID      PID   PPID  STIME CMD
maqhawe  6720  6715  08:10 python3 /usr/bin/wsdd --no-host --discovery --listen /run/user/1000/gvfsd/wsdd
```
- `/usr/bin/wsdd` is a system tool installed by Ubuntu, not a script in `/tmp` or my home folder.
- It runs as my user, not root, and started at login.
- `--discovery --no-host` means it only *looks for* Windows PCs on the network (for the Files app) and doesn't advertise my laptop.

**Verdict:** benign, expected OS behaviour (a **true negative**).

## Step 3: who can reach it? (`ufw`)
```text
$ sudo ufw status verbose
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)
8080/tcp        ALLOW IN    Anywhere
8080/tcp (v6)   ALLOW IN    Anywhere (v6)
```
- **Good:** the firewall is active and denies incoming connections by default.
- **Finding:** a leftover rule opened **8080/tcp to Anywhere**. Nothing was listening on 8080 that day, but if anything ever did (a test web server or a script), it would be instantly reachable, including on public Wi-Fi.
- **Fix:** `sudo ufw delete allow 8080/tcp` removed both the IPv4 and IPv6 rules. I re-checked and no ALLOW rules were left.
- **If I need it again:** allow my LAN only: `sudo ufw allow from 192.168.8.0/24 to any port 8080 proto tcp`

## Ticket
```text
ALERT    Unknown process python3 (PID 6720) listening on UDP 3702, 52795, 58493
CHECKED  ss -tulnp (owner), ps -fp 6720 (command line, user, start time)
FINDING  /usr/bin/wsdd in discovery-only mode, started by gvfsd at login,
         running as my user, no TCP ports exposed
VERDICT  Benign. True negative. Expected Ubuntu behaviour
ACTION   None for wsdd. Firewall review: stale 8080 rule removed and verified
```

## Checkpoint: why should port 3306 (MySQL) never face the internet?
Bots scan the internet for open database ports all day and try default passwords, brute force or known flaws. **Confidentiality** is most at risk, because attackers read and copy the data first (a POPIA-reportable breach). Integrity and availability follow if they change, delete or ransom it.
**Fix:** bind MySQL to `127.0.0.1`, block 3306 at the firewall, use a VPN or SSH tunnel for remote access, and give each app its own least-privilege DB user.

## Lessons
- Never trust a process name: check the full command line, the user and the parent.
- Firewall rule hygiene is least privilege for the network: remove rules nobody uses.
