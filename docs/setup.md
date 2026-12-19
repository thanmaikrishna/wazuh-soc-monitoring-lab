# Setup guide

How the lab is built and tested. The values below (versions, IPs, port, test
commands) come from the project screenshots and demo video. The install
commands are the standard Wazuh 4.7 procedure; check them against the official
Wazuh documentation for your version before running them.

## 1. Lab layout

| VM | OS | Role | IP in the lab |
|---|---|---|---|
| `Ubuntu-SOC` | Ubuntu Linux | Wazuh server (manager + indexer + dashboard) | 192.168.56.102 |
| `Ubuntu-endpoint` | Ubuntu 24.04 LTS | Monitored endpoint (Wazuh agent 4.7.3) | 192.168.56.103 |

- Hypervisor: VirtualBox, both VMs on the same host-only network (192.168.56.0/24).
- Host: laptop with hardware virtualisation (VT-x/AMD-V) enabled; 8 GB RAM minimum, 16 GB recommended.
- Take a snapshot of each VM before installing anything, so you can roll back.

## 2. Install the Wazuh server (on Ubuntu-SOC)

Standard all-in-one install:

```bash
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

At the end the installer prints the admin username and password. Save them
(do not commit them to this repository). Open the dashboard at
`https://192.168.56.102` from a browser on the host or endpoint.

## 3. Install and enroll the agent (on Ubuntu-endpoint)

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.3-1_amd64.deb
sudo WAZUH_MANAGER='192.168.56.102' dpkg -i ./wazuh-agent_4.7.3-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Agent 4.7.3 matches the 4.7.x server. The agent version must not be newer than the manager.

## 4. Verify connectivity

On the endpoint:

```bash
nc -zv 192.168.56.102 1514        # should report: succeeded
sudo systemctl restart wazuh-agent
sudo tail -f /var/ossec/logs/ossec.log
```

In `ossec.log` look for the agent connecting to the server, the SCA scan
(`cis_ubuntu22-04` policy was loaded), the syscollector inventory and the FIM
sync module starting. In the dashboard, **Agents** should show 1 active,
100% coverage.

## 5. Generate test activity (on the endpoint)

These are the commands used in the demo video:

```bash
# failed authentication: enter a wrong password at a sudo prompt and at the login screen
sudo ls

# attempt to write to a protected file as a normal user
echo "hack attempt" | sudo tee -a /etc/passw      # fails (no such file)

# privileged commands that create files
sudo touch /tmp/hackfile
echo "attack simulation" | sudo tee -a /etc/testfile
```

## 6. See the results in Wazuh

Dashboard → **Modules → Security events** (filter by agent 010) or **MITRE ATT&CK**.
Expected alerts for the activity above:

| Activity | Wazuh rule | Description |
|---|---|---|
| Opening a session (login or `sudo`) | 5501 / 5502 | PAM: login session opened / closed |
| `sudo` to root | 5402 | Successful sudo to ROOT executed |
| Wrong password at login or `sudo` | authentication failure alerts | counted in "Authentication failure" |
| Blocked by the OS profile | 52002 | AppArmor DENIED |

## 7. Not covered here

Shuffle and TheHive are not part of this setup (see the design page for the
planned integration).
