# `> cat parts.log`

Everything I'm buying to turn the PC into a lab, and where each part stands. Most of the small stuff comes from AliExpress. The SSD I'm buying in a normal shop, because fake drives on there are a real thing and this is the drive the whole lab lives on.

| Part | Why | Status |
|---|---|---|
| Cat6 patch cables, 5 pack | Wiring the lab up | Ordered |
| Intel I226 2.5G network card | Gives the lab its own port, so lab traffic never mixes with my home network | Ordered |
| EDUP AX1672 USB WiFi adapter (MT7921AU) | Monitor mode and packet injection from Kali, for WiFi attacks on my own network | Ordered |
| 500 GB M.2 NVMe SSD | The PC came without a drive, so this is where Proxmox and all the VMs go | Still need to buy |
| Managed switch | VLANs and port mirroring on real hardware | Picking one |

## The switch thing

I first bought a TP-Link TL-SG1016D, a 16 port gigabit switch. Turns out it's unmanaged, so no VLANs and no port mirroring, which kind of defeats the point in a security lab. It's going back and I'm getting a managed one instead.

Lesson learned: if the box doesn't say managed, smart or 802.1Q VLAN somewhere, it can't split a network.

## Later, when money allows

1. More RAM, going from 16 to 32 GB so more VMs can run at once
2. A second drive for logs and ISOs
3. Maybe a small fanless firewall box, so the lab firewall isn't a VM on the same machine it protects

---

<sub><code>// part of <a href="https://github.com/1mTojii">1mTojii</a>'s lab.</code></sub>
