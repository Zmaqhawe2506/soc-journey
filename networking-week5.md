# Networking Lab: Mapping and Troubleshooting My Own Network

**Course:** Cybersecurity from Zero, Vol 1 Week 5 (addresses and names)
**Date:** 5 December 2026
**Tools:** ip route, host, ping (Ubuntu terminal)

## Summary
I mapped the path my traffic takes to the internet and investigated why my
connection was slow. By testing each hop, I proved the fault was beyond my
router (the mobile network), not my laptop or Wi-Fi.

## 1. Where does my traffic go?
`ip route | grep default` → `default via 192.168.8.1 dev wlp0s20f3 proto dhcp src 192.168.8.23`
- Router (default gateway): 192.168.8.1, an LTE mobile router
- My laptop: 192.168.8.23 on Wi-Fi, address assigned by DHCP
- All private addresses: they only work inside my home network

## 2. DNS lookups (passive reconnaissance)
`host sparklingpro.co.za`
- A record: the site is hosted on a public IP at a shared hosting provider
- MX records: two mail servers with priorities 10 and 20 (primary + backup = availability)
- Reverse lookup (PTR) showed the IP belongs to a shared DirectAdmin server

Lesson: public DNS reveals the hosting company, control panel and mail setup
without touching the server. Attackers start here, so defenders should know
what their own DNS reveals.

## 3. Troubleshooting a slow connection
| Test | Avg time | Packet loss | Verdict |
|---|---|---|---|
| Laptop → router | ~3 ms | 0% | Healthy |
| Laptop → Google (Johannesburg) | ~1,790 ms | 25% | Problem |

**Conclusion:** the Wi-Fi link is healthy; the delay and loss start after the
router (mobile signal or provider congestion). TTL values confirmed it:
64 from the router (0 hops), 116 from Google (~12 hops).

## What I learned
- The default gateway is the "door" all traffic uses to leave the network
- DNS turns names into IPs; reverse DNS turns IPs back into server names
- To find a fault, test each hop of the path and back the verdict with evidence
- Sanitise output before sharing: redact MAC addresses, global IPv6 and public IPs of your own devices

## Defender checkpoint
*"300 failed logins from 102.65.44.9: inside or outside?"*
Outside: it's a public IP, not in 10.x, 172.16-31.x or 192.168.x. As
