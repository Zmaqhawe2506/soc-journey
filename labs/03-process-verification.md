# Lab 03 · Is this process what it claims to be?

**Date:** 6 December 2026 · **Host:** my laptop · **Course:** Vol 1 Week 7 (processes, services, firewall)

Process names can lie. Malware sometimes names itself like a kernel thread, such as `[kworker/0:1]`, hoping nobody looks closely. Linux keeps the real evidence in `/proc`.

## Proving what a process is
```text
$ sudo ls -l /proc/1/exe /proc/2/exe /proc/6720/exe
/proc/1/exe -> /usr/lib/systemd/systemd
ls: cannot access '/proc/2/exe': No such file or directory
/proc/6720/exe -> /usr/bin/python3.14

$ cat /proc/6720/cmdline | tr '\0' ' '; echo
python3 /usr/bin/wsdd --no-host --discovery --listen /run/user/1000/gvfsd/wsdd
```
| PID | What the evidence says |
|-----|------------------------|
| 1 | A real program on disk (systemd). Genuine |
| 2 | A real kernel thread: there is no file behind it, so the error **is** the pass result. A "kworker" whose exe points to a file (especially in `/tmp` or `/dev/shm`) would be a fake |
| 6720 | A script: exe only shows the interpreter, so for python/bash/node you **must** also check `cmdline` |

`cmdline` matched `ps -fp 6720` word for word. Two independent sources agreeing makes the verdict stronger.

**Mistake I made:** I typed `/proc/PID/exe` literally the first time. PID is a placeholder for the real number.

## Services and persistence
```text
$ systemctl list-units --type=service --state=running   (trimmed: 22 services)
avahi-daemon  bluetooth  chrony  cron  cups-browsed  cups
ModemManager  NetworkManager  ollama  rsyslog ...
```
- Each service maps to a port from Lab 02 (avahi = 5353, chrony = 323, cups = 631, ollama = 11434).
- **Good sign:** no `ssh.service`, so nothing accepts remote logins.
- **Attack surface to review:** bluetooth, cups-browsed, ModemManager and ollama. Change one at a time with `sudo systemctl disable --now NAME`, then test. That's change management, even on a laptop.

Malware survives reboots through **persistence**. Where I check:

| Place | Command (read-only) | Red flag |
|---|---|---|
| Drop zones | `ls -la /tmp /dev/shm` | A program or hidden folder |
| Login autostart | `ls -la ~/.config/autostart` | An entry I can't explain |
| User services | `ls ~/.config/systemd/user` | A service I didn't create |
| Scheduled tasks | `crontab -l`, `ls /etc/cron.d` | A job running every minute |
| SSH keys | `ls -la ~/.ssh` | An `authorized_keys` file I didn't create |
| Login script | `tail -20 ~/.bashrc` | `curl`, `wget`, `nc` or `base64` |
| Second root | `awk -F: '$3==0' /etc/passwd` | Anything other than root |

## Checkpoint: one unknown process at 95% CPU all day
- **Innocent:** a stuck or buggy program, or a system task such as file indexing or updates.
- **Suspicious:** a **cryptominer** (cryptojacking). Spyware stays quiet; a miner is the classic "one unknown process, high CPU, all day".
- **How I'd check:** `ps aux --sort=-%cpu | head` → `ps -fp PID` → `ls -l /proc/PID/exe` → `cmdline` (look for pool, stratum, wallet) → `ss -tnp` (a constant connection to a mining pool).

**Lesson:** match the *symptom* to the *kind* of malware, and read the key words in the question.
