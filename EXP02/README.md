# Reconnaissance

Reconnaissance means collecting publicly available information about a target system or network. This is usually the first step before any security testing.

There are two types:

| Type | Meaning |
|---|---|
| Passive Reconnaissance | Gathers data **without** direct interaction with the target |
| Active Reconnaissance | Gathers data **with** direct interaction with the target |

---

## Passive Reconnaissance

We collect information without touching the target directly. The target does not know we are looking.

```
whois example.com
```
> Collect domain details (owner, registrar, registration date, etc.)

```
nslookup example.com
```
> Obtain IP address of the domain

---

## Active Reconnaissance

We collect information by directly interacting with the target. The target may notice this activity.

```
traceroute example.com
```
> Show the path (hops/routers) that data takes to reach the target. Packets travel through the target's network and often reach the target directly, so this counts as active recon (even though it's low-impact).

```
ping example.com
```
> Check if we can reach the target (is it alive/online)

```
nmap example.com
```
> Check what services/ports are running on the target
