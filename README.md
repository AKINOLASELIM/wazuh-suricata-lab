# Network IDS Integration: Suricata with Wazuh

A home lab that sends Suricata network alerts to a Wazuh SIEM, adding network monitoring to host-based monitoring. Suricata runs in IDS mode, so it detects and alerts but does not block.

Write-up on Medium: [Network IDS integration with SIEM tools](https://medium.com/@skizzydera/network-ids-integration-with-siem-tools-9bf58d075dcb)

## Objectives

- Add network intrusion detection to an existing Wazuh lab
- Forward Suricata alerts to the Wazuh manager
- Test detection and analyse the alerts as a SOC analyst would

## Topology

VirtualBox host-only network `192.168.56.0/24`.

```mermaid
flowchart LR
    K["Kali host (.1)<br>Wazuh agent"] -- "ping, Nmap" --> S
    K -- "agent logs" --> M
    W["Windows 10 VM (.101)<br>Wazuh agent"] -- "agent logs" --> M
    subgraph U["Ubuntu Server VM (.102)"]
        S["Suricata (enp0s8)"] -- "eve.json" --> M["Wazuh manager"]
        M --> D["Indexer and dashboard"]
    end
```

## Setup

1. Install Suricata on the Ubuntu Wazuh server, following the [Wazuh network IDS guide](https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html).
2. Download the Emerging Threats Open rules: `sudo suricata-update`
3. Add a test rule to `/etc/suricata/rules/local.rules`:

```
alert icmp any any -> any any (msg:"LAB ICMP test"; sid:1000001; rev:1;)
```

4. Set these values in `/etc/suricata/suricata.yaml`:

```yaml
HOME_NET: "[192.168.56.0/24]"
EXTERNAL_NET: "any"
af-packet:
  - interface: enp0s8
default-rule-path: /var/lib/suricata/rules
rule-files:
  - suricata.rules
  - /etc/suricata/rules/local.rules
```

5. Add the log source to `/var/ossec/etc/ossec.conf` on the manager (no agent is needed there):

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

6. Restart both services: `sudo systemctl restart suricata wazuh-manager`

## Testing and results

Traffic was sent from Kali to the Ubuntu server. Filter used in Threat Hunting: `rule.groups:suricata`.

![Detection tests and the alerts they produced](images/suricata-tests.png)

### Ping test

![Wazuh dashboard showing LAB ICMP test alerts](images/dashboard-icmp-alerts.png)

### Nmap scan

![Wazuh dashboard showing Nmap scan alerts and one alert's details](images/dashboard-nmap-alerts.png)

## Alert analysis

![Analysis of one HTTP alert](images/alert-analysis.png)

This alert is weak on its own. Alongside the Nmap alerts from the same source and time window, it points to reconnaissance.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| No alerts for ping | Only 359 rules loaded and none matched. Added the local ICMP rule. |
| Full ruleset not loading | Duplicate settings at the bottom of `suricata.yaml` pointed to another rule folder. Removed them. |
| Suricata files "not found" | Commands were run on Kali instead of the Ubuntu VM. |

## Limitations and next steps

- Suricata only detects; it does not block.
- Detection of traffic involving the Windows VM has not been verified.
- [ ] Scan the Windows VM to confirm promiscuous mode works
- [ ] Compare Suricata alerts with Windows agent logs

All tests were run in my own isolated lab.
