# SOC Journey: Maqhawe Zulu

Aspiring SOC Analyst based in KwaZulu-Natal, South Africa.
I'm building hands-on blue team skills and documenting everything I learn.

Every lab here was done on my own laptop (Ubuntu 26.04) or my own systems, and written up the way a SOC analyst closes a ticket: **what I saw, what I checked, the verdict and the fix.**

## What I'm working on
- Cybersecurity from Zero (Linux, networking, logs, attacks and defences): Vol 1 Weeks 1–7 done
- OverTheWire Bandit: levels 0–10 complete
- TryHackMe: Pre Security → Cyber Security 101 → SOC Level 1
- CompTIA Security+ (SY0-801)
- Python for defenders: from basics to small SOC tools

## Labs and write-ups
| # | Write-up | Skills | Security+ |
|---|----------|--------|-----------|
| 00 | [Bandit 0–10: what I learned](bandit-0-10.md) | Linux CLI, `find`, `grep`, pipes, `strings` | Foundations |
| 01 | [Networking: mapping and troubleshooting my own network](networking-week5.md) | `ip route`, `host`, `ping`, fault isolation | 4.x troubleshooting |
| 02 | [Port audit: what is listening on my laptop?](labs/02-port-audit.md) | `ss -tulnp`, `ps`, `ufw`, ticket write-up | 2.3, 4.1, 4.5 |
| 03 | [Is this process what it claims to be?](labs/03-process-verification.md) | `/proc`, `systemctl`, persistence checks | 2.4, 4.8 |
| 04 | [Threat hunt: hidden programs in my home folder](labs/04-threat-hunt-home-folder.md) | `find`, `file`, ELF, supply-chain integrity | 2.3, 4.8 |
| 05 | [Patching a web app: when the fix breaks the build](labs/05-dependency-patching.md) | `npm audit`, triage, change management, git baseline | 1.3, 4.3 |
| 06 | [Hashing: proving integrity](labs/06-hashing.md) | `sha256sum`, avalanche effect | 1.4 |

## Python practice
[python-basics/](python-basics/): my own practice files, one chapter at a time (predict → type → run → break → fix).

## Rules I follow
- I only test systems I own or have permission to test.
- Outputs are redacted before they go online: no public IPs, MAC addresses, global IPv6 addresses, tokens or passwords.
- Client systems are never named. Bandit passwords are never shared.

## Background
Former Starbucks barista trainer (trained 12+ staff) and small-business owner.
I build PHP/MySQL websites and back offices through Krypto Designz.
