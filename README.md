<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Tojii's Lab - isolated home lab, attack, defend and write up" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planning-0a0a12?style=for-the-badge&labelColor=00f0ff&color=0a0a12" alt="Status: planning" />
</p>

A home lab for practising security hands-on, built at home and written up here as it grows.

> [!NOTE]
> **Status: planning.** Nothing is built yet, so there's nothing to run in this repo for now. I'd rather list it honestly as work in progress than pretend it exists.

## `> cat plan.txt`

- **An isolated network**, so I can break things without touching the rest of my home network
- **Machines to attack and defend:** deliberately vulnerable targets, plus Linux and Windows machines to monitor
- **Logging and detection**, so I can see what my own attacks look like from the blue team side
- **A test range for my own tools:** run [RedTeam-tools](https://github.com/1mTojii/RedTeam-tools) against the lab and check what [BlueTeam-tools](https://github.com/1mTojii/BlueTeam-tools) actually catches

## `> ls ./coming`

| What | Why |
|---|---|
| Network and setup notes | So anyone, including future me, can rebuild it |
| Config files and scripts | The real setup, not just screenshots of it |
| Write-ups | For each test: what I tried, what broke, how it showed up in the logs, and what I learned |

## `> roadmap`

- [ ] Pick the hardware and hypervisor
- [ ] Split the lab off into its own network
- [ ] First vulnerable target and first monitored machine
- [ ] Central logging
- [ ] First write-up: one of my own tools against the lab

---

<sub><code>// everything here is for learning, on hardware and systems I own. part of <a href="https://github.com/1mTojii">1mTojii</a>'s lab.</code></sub>
