# Cisco Brute-Force Protection (IOS XE + ASA)

**Author:** Md Mahbubul Alam — CCIE Enterprise Infrastructure #61486
**Website:** https://md-mahbubul-alam.github.io · **GitHub:** https://github.com/md-mahbubul-alam

The Cisco version of my
[MikroTik three-stage brute-force protection](https://github.com/md-mahbubul-alam/mikrotik-brute-force-protection):
stop password brute force against SSH and management access
automatically, without manually blocking IPs.

## First, an honest difference

MikroTik RouterOS has staged address lists, so the trap there is
per-source-IP: stage1 → stage2 → stage3 → 24-hour blacklist.

Cisco has no staged address lists. IOS XE and ASA solve the same
problem with different native tools. The outcome is the same — repeat
offenders get cut off automatically — but the mechanism is not a copy
of the MikroTik one. This repository gives you both platforms:

| MikroTik idea | Cisco IOS XE equivalent | Cisco ASA equivalent |
|---------------|------------------------|----------------------|
| Accept established/related, drop invalid | ZBFW `inspect` policy | Stateful inspection (built in) |
| Stage lists count repeat attempts | `login block-for` counts failed logins | Threat detection counts scanning behaviour |
| 24-hour blacklist drop | Quiet mode for 86400 s | Automatic `shun` for 86400 s |
| Trusted admin whitelist | `login quiet-mode access-class` | `shun except` + SSH source restriction |
| CPU stays calm | CoPP rate-limits management ports | TCP intercept statistics + shun |

## What's inside

### `cisco-ios-xe-brute-force.cfg` — routers / IOS XE

- **The trap:** `login block-for 86400 attempts 3 within 60` — three
  failed logins in 60 seconds puts the router in quiet mode for
  24 hours. Trusted admins in the `ADMIN-TRUSTED` ACL stay exempt.
- **Watch before you enforce:** `login watch-for` counts failures and
  logs them without blocking, so you can observe attack volume first.
- **SSH hardening:** SSHv2 only, short timeout, two authentication
  retries, VTY lines restricted to trusted sources.
- **CoPP:** control-plane policing caps new SSH/HTTPS packets at
  128 kbps before they can load the CPU.
- **ZBFW:** stateful inspection so return traffic passes and
  unsolicited inbound packets drop with a log.

### `cisco-asa-brute-force.cfg` — ASA firewalls

- **Management lockdown:** SSH/ASDM accepted only from your trusted IP.
- **AAA lockout:** `aaa local authentication attempts max-fail 3` —
  three wrong passwords lock the local account.
- **Threat detection + shun:** scanning hosts are blocked
  automatically for 24 hours, with your admin IP excepted.
- **Logging** so every failure is visible.

## Before you apply — read this

- **Whitelist yourself first.** Replace `203.0.113.10` with your own
  management IP in every file, or you can lock yourself out.
- **Keep a console session open** while testing, and test from a
  non-trusted network.
- On IOS XE, quiet mode blocks *all* new logins except trusted
  sources — it is not per-IP like MikroTik. An attacker can trigger
  quiet mode and deny login to other non-trusted admins. That is the
  price of the native tool, and why the trusted ACL matters. If you
  need true per-IP staging on Cisco, that requires EEM/TCL automation
  or an external syslog-driven blocker — a bigger build than a config
  snippet, and I would rather say so than pretend otherwise.

## Verify

IOS XE:

```
show login
show login failures
show policy-map control-plane
```

ASA:

```
show threat-detection scanning-threat
show shun
show aaa local user lockout
```

## Customise

- **Strikes and window:** `attempts 3 within 60` — raise attempts for
  a gentler trap, shorten the window for a stricter one.
- **Lockout time:** `86400` seconds = 24 hours on both platforms.
- **CoPP rate:** 128 kbps suits a small router; scale to your CPU.

## License

MIT — use it, adapt it, ship it. Attribution appreciated.

---

*Md Mahbubul Alam researches AI-driven threat detection and mitigation
for U.S. critical infrastructure networks, after 10+ years operating
ISP, IIG, NIX and IP-core networks. More at
https://md-mahbubul-alam.github.io*
