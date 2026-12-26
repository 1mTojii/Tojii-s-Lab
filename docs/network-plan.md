# `> cat network-plan.txt`

How the lab network is going to look. Nothing here is built yet, this is the plan I'm building towards once the SSD is in.

## The idea

The lab should never be able to touch my real home network. Everything goes through OPNsense, and OPNsense decides what can talk to what.

```
   home router
        │
   onboard port (WAN)
        │
 ┌──────┴──────────────── Proxmox host ────────────────────┐
 │                                                          │
 │   OPNsense VM  ── firewall between home and the lab      │
 │        │                                                 │
 │        ├── VLAN 10  attack     Kali                      │
 │        ├── VLAN 20  victims    Windows, Linux targets    │
 │        └── VLAN 30  monitor    Wazuh                     │
 │                                                          │
 └──────┬───────────────────────────────────────────────────┘
        │
   Intel I226 port (lab LAN)
        │
   managed switch  ── real devices like my laptop or a Pi
```

## Segments

| VLAN | Name | What lives there | Can reach |
|---|---|---|---|
| 10 | attack | Kali | The victims, nothing else |
| 20 | victims | Windows and Linux targets | Nothing, they only answer |
| 30 | monitor | Wazuh | Collects logs from every segment |

The lab gets no internet by default. When a VM needs updates I'll open it up for that one machine and close it again after.

## Watching the traffic

Wazuh gets the logs from the agents on each machine. For raw network traffic, Proxmox can mirror a bridge to a sensor VM, so I can see my own attacks on the wire and not only in the logs. Once the managed switch is here, port mirroring on it covers the real devices too.

## Why VMs

Every machine is a VM, so before each test I take a snapshot. If something breaks or gets properly owned, I roll it back in seconds and run the test again.

---

<sub><code>// part of <a href="https://github.com/1mTojii">1mTojii</a>'s lab.</code></sub>
