# Design

This page documents the **design** of the project. Read it together with the
status table below, because only part of the design was built in the lab.

| Layer | Tool | Status |
|---|---|---|
| Endpoint monitoring (agent, logs, FIM, SCA) | Wazuh agent | Implemented and demonstrated |
| Log analysis and alerting (SIEM) | Wazuh manager, indexer, dashboard | Implemented and demonstrated |
| MITRE ATT&CK mapping of alerts | Wazuh dashboard | Implemented and demonstrated |
| Alert automation / orchestration (SOAR) | Shuffle | Design only, not implemented |
| Incident / case management | TheHive | Design only, not implemented |
| Notifications (email, Telegram, webhook) | Shuffle workflows | Design only, not implemented |

## Implemented lab

![Implemented lab](design/implemented-lab.svg)

## Planned architecture design

![Architecture design](design/architecture-design.png)

Endpoints run Wazuh agents that send logs and events to the central SOC server.
The Wazuh server analyses them against rules and raises alerts. In the full
design the alerts are passed to Shuffle for automation and then to TheHive for
case handling, with notifications to the analyst. The implemented lab covers the
first part of this flow (endpoint agent to Wazuh alerts and dashboard).

## Low-level design

![Low level design](design/low-level-design.png)

Six logical modules: data collection, log processing, alert generation,
automation, incident management and user interface, with a database storing
logs, alerts, incidents and configuration. Modules 1 to 3 and 6 (through the
Wazuh dashboard) correspond to what was built. Modules 4 and 5 are design only.

## Detection and alert flow (pseudocode)

```
loop continuously
    receive logs from endpoint agents
    for each log:
        analyse log against rules
        if suspicious:
            create alert (severity, source, type)
            show alert on dashboard
            [design only] send alert to automation module
            [design only] if critical: create incident case
```

## Requirements used

- Host: Intel Core i5 or better, 8 GB RAM minimum (16 GB recommended), about 100 GB free disk, hardware virtualisation enabled.
- Software: Ubuntu Linux VMs, VirtualBox, Wazuh, a web browser for the dashboard, Bash.
