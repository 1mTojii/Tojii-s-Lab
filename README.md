<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Tojii's Lab, isolated home lab, attack, defend and write up" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-building-0a0a12?style=for-the-badge&labelColor=00f0ff&color=0a0a12" alt="Status: building" />
</p>

A home lab for practising security hands-on, built at home and written up here as it grows.

> [!NOTE]
> **Status: building.** I got the hardware! The PC is here and most of the parts are ordered, but the lab isn't running yet because it still needs an SSD. Nothing to run in this repo for now, I'd rather be honest about that than pretend it exists.

## `> cat plan.txt`

- **An isolated network**, so I can break things without touching the rest of my home network
- **Machines to attack and defend:** deliberately vulnerable targets, plus Linux and Windows machines to monitor
- **Logging and detection**, so I can see what my own attacks look like from the blue team side
- **A test range for my own tools:** run [RedTeam-tools](https://github.com/1mTojii/RedTeam-tools) against the lab and check what [BlueTeam-tools](https://github.com/1mTojii/BlueTeam-tools) actually catches

## `> ls ./hardware ./docs`

| File | What's in it |
|---|---|
| [hardware/specs.md](hardware/specs.md) | The PC the lab runs on and what it will run |
| [hardware/parts.md](hardware/parts.md) | Parts I'm buying and where each one stands |
| [docs/network-plan.md](docs/network-plan.md) | How the lab network is split up and watched |

## `> ls ./coming`

| What | Why |
|---|---|
| Network and setup notes | So anyone, including future me, can rebuild it |
| Config files and scripts | The real setup, not just screenshots of it |
| Write-ups | For each test: what I tried, what broke, how it showed up in the logs, and what I learned |

## `> roadmap`

- [x] Pick the hardware and hypervisor (a desktop running Proxmox)
- [ ] Get the last parts in, mainly the SSD and a managed switch
- [ ] Split the lab off into its own network
- [ ] First vulnerable target and first monitored machine
- [ ] Central logging
- [ ] First write-up: one of my own tools against the lab

---

<sub><code>// everything here is for learning, on hardware and systems I own. part of <a href="https://github.com/1mTojii">1mTojii</a>'s lab.</code></sub>
