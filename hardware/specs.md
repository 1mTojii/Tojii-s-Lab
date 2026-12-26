# `> lscpu --lab`

This is the box the whole lab runs on. I bought it off a friend in December 2026. It's a normal desktop, not a server, but it's way more than enough to run a bunch of VMs at once.

| Part | What it is |
|---|---|
| CPU | Intel Core i5, 12th gen |
| Cooling | Water cooled |
| RAM | 16 GB DDR4 |
| GPU | NVIDIA RTX 2060 |
| Storage | Nothing yet, a 500 GB M.2 NVMe SSD is getting bought |
| Network | Onboard gigabit port, plus an Intel I226 2.5G card on the way |

## What it will run

The plan is to wipe it and put Proxmox on it, so everything in the lab is a VM I can snapshot, break and roll back.

1. OPNsense as the lab firewall and router
2. Wazuh as the SIEM, catching logs from every lab machine
3. Kali for attacking
4. A couple of Windows and Linux victims to attack and monitor

## Things I know will be tight

16 GB of RAM is the real limit. Wazuh alone wants around 8 GB, and Windows VMs are hungry too, so I'll probably only run a few things at the same time until I can afford more RAM. The 500 GB SSD is enough to start, but logs grow, so a second drive will come later.

The RTX 2060 isn't really needed for the lab itself. It's nice to have for password cracking practice with hashcat, and maybe for running a small local LLM later.

---

<sub><code>// part of <a href="https://github.com/1mTojii">1mTojii</a>'s lab.</code></sub>
