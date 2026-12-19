# Security Event Monitoring Lab with Wazuh

A small virtual SOC lab. An Ubuntu endpoint runs a Wazuh agent and reports to an
Ubuntu SOC server running Wazuh. Test activity on the endpoint produces alerts that
are mapped to MITRE ATT&CK and viewed in the Wazuh dashboard.

Final-year project, 2025-26. Built and documented by me.

**Demo video:** [demo/wazuh-soc-lab-demo.mp4](demo/wazuh-soc-lab-demo.mp4) (about 4 minutes)

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [What was demonstrated](#what-was-demonstrated)
- [Screenshots](#screenshots)
- [How to reproduce](#how-to-reproduce)
- [Troubleshooting](#troubleshooting)
- [Scope and limitations](#scope-and-limitations)
- [Future work](#future-work)
- [Repository structure](#repository-structure)
- [License](#license)

## Overview

Traditional SOCs rely on manual analysis of large volumes of alerts. This project
studies the monitoring and detection part of an automated SOC using open-source
tools: Wazuh agents collect logs from an endpoint, the Wazuh manager analyses them
against rules, and the dashboard shows the alerts and their MITRE ATT&CK mapping.

| Component | Details |
|---|---|
| SOC server | Ubuntu VM running Wazuh (manager, indexer, dashboard); manager name `Ubuntu-SOC`, 192.168.56.102 |
| Endpoint | Ubuntu 24.04 LTS VM running Wazuh agent 4.7.3 (agent ID 010, `Ubuntu-endpoint`), 192.168.56.103 |
| Network | VirtualBox host-only network; agent connects to the manager on TCP 1514 |

## Architecture

What was built:

![Implemented lab](docs/design/implemented-lab.svg)

The full planned design (including Shuffle automation and TheHive case management,
which were **not** implemented) is in [docs/design.md](docs/design.md).

## Prerequisites

- Laptop or desktop with hardware virtualisation (VT-x / AMD-V) enabled, 8 GB RAM minimum (16 GB recommended), about 100 GB free disk
- VirtualBox (or VMware Workstation)
- Ubuntu Linux ISO for both VMs
- Wazuh 4.7.x packages (installed from the official Wazuh repository)
- A web browser to open the Wazuh dashboard

## What was demonstrated

1. Agent enrollment and connectivity: the endpoint shows as *Active*, 100% agent coverage.
2. Log collection, security configuration assessment (SCA) and file integrity monitoring (FIM) modules running on the agent.
3. Test activity on the endpoint, then the alerts it produced:
   - failed password attempts at login and at `sudo`
   - a failed attempt to append to a protected file with `sudo tee`
   - `sudo touch /tmp/hackfile` and a write to `/etc/testfile`
4. Alerts seen in the dashboard (rule IDs as shown by Wazuh):
   - `5501` PAM: Login session opened (MITRE T1078)
   - `5502` PAM: Login session closed
   - `5402` Successful sudo to ROOT executed (MITRE T1548.003)
   - `52002` AppArmor DENIED
   - authentication failure and success counters on the Security Events dashboard
5. MITRE ATT&CK view of the alerts by tactic (Defense Evasion, Privilege Escalation, Persistence, Initial Access).

## Screenshots

| | |
|---|---|
| ![Overview](docs/screenshots/01-wazuh-security-events-overview.png) | ![Alerts](docs/screenshots/02-security-alerts-pam-sudo.png) |
| ![Commands](docs/screenshots/03-endpoint-test-commands.png) | ![Agent](docs/screenshots/04-agent-010-dashboard.png) |
| ![MITRE](docs/screenshots/05-mitre-attack-dashboard.png) | ![Table](docs/screenshots/06-mitre-alert-table.png) |
| ![Modules](docs/screenshots/07-wazuh-dashboard-modules.png) | ![AppArmor](docs/screenshots/08-security-events-apparmor.png) |
| ![Agent details](docs/screenshots/09-agent-details-mitre-pci.png) | ![Agents](docs/screenshots/10-agents-status.png) |
| ![Terminal](docs/screenshots/11-agent-connectivity-terminal.png) | |

Screenshots 1-6 are frames from the demo video (June 2026). Screenshots 7-11 were taken
during setup (March-April 2026): agent registration, the connectivity check
(`nc -zv <server> 1514`), and the agent reconnecting after the server was unavailable.

## How to reproduce

Step-by-step setup, agent enrollment, verification and the test commands are in
[docs/setup.md](docs/setup.md).

## Troubleshooting

- **Agent shows Disconnected / "Server unavailable" in `ossec.log`:** check that the
  server VM is running and reachable (`ping`, then `nc -zv <server-ip> 1514`), then
  `sudo systemctl restart wazuh-agent`. In this lab the agent logged the server as
  unavailable, retried, and reconnected on its own.
- **Dashboard not loading:** confirm the Wazuh services are running on the server VM and use `https://<server-ip>`.
- **No alerts for your test:** set the dashboard time range to a recent window and filter on the agent.
- **Agent will not register:** the agent version must not be newer than the manager version.

## Scope and limitations

- Single endpoint, small lab, predefined Wazuh rules only (no custom rules).
- Test activity was simple manual commands, not a full attack simulation.
- No performance or detection-rate measurements were taken.
- Automated alert handling (Shuffle) and case management (TheHive) were part of the
  original design but were **not implemented**. Everything under "What was demonstrated" is Wazuh only.

## Future work

Automated alert handling with Shuffle, case management with TheHive, more endpoints
(including Windows with Sysmon), realistic attack scenarios and measured detection results.

## Repository structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── demo/
│   └── wazuh-soc-lab-demo.mp4
└── docs/
    ├── setup.md              step-by-step lab setup and test commands
    ├── design.md             architecture, low-level design, implementation status
    ├── design/               diagrams
    └── screenshots/          dashboard and terminal screenshots
```

## License

MIT, see [LICENSE](LICENSE). All activity was done on my own virtual machines in an
isolated lab network. VM images are not included.
