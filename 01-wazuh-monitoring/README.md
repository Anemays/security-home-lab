# 01 — Wazuh Monitoring

## Objective

Build a lab-scale centralized log monitoring setup with Wazuh v4.14.12 (open-source SIEM platform), connect Linux and Windows endpoints, and verify that authentication activity is delivered to and detected by Wazuh rules.

## Roles and addresses

| Role | Name in Wazuh | ID | Host-only address | Notes |
|---|---|---|---|---|
| Manager / indexer / dashboard | `wazuh-server` | 000 | 192.168.56.102 | Wazuh OVA all-in-one |
| Linux endpoint | `ubuntu-target` | 001 | 192.168.56.101 | Ubuntu 26.04.1 LTS |
| Windows endpoint | `windows-endpoint` | 002 | 192.168.56.104 | Windows 11 Home 10.0.26300 |

The dashboard is accessed from the host via `https://192.168.56.102`. The Windows endpoint also has a NAT (Network Address Translation) adapter, so the dashboard displays its NAT interface IP (`10.0.2.15`); enrollment is still performed through the manager address `192.168.56.102`.

## Steps performed

1. **Verify manager services** — `wazuh-manager`, `wazuh-indexer`, and `wazuh-dashboard` were running on the OVA; the manager API was tested and responded with an authentication token.
2. **Deploy the Ubuntu agent** — the `wazuh-agent_4.14.12-1_amd64.deb` package was installed with `WAZUH_MANAGER=192.168.56.102` and `WAZUH_AGENT_NAME=ubuntu-target`, then the service was enabled and started.
3. **Deploy the Windows agent** — `wazuh-agent-4.14.12-1.msi` was installed via `msiexec` with the same manager and agent name parameters, then the `WazuhSvc` service was confirmed to be running.
4. **Verify enrollment** — both agents registered automatically through `wazuh-authd` (the agent registration service on the manager) and showed `active` status in the API and dashboard.
5. **Test log delivery** — failed login attempts were made from the host to Ubuntu and Windows. Alerts appeared in Wazuh, including:
   - Ubuntu: rules `5760` (sshd authentication failed), `5503` (PAM login failed), `5557` (unix_chkpwd password check failed).
   - Windows: rules `60122` (Logon Failure, Event ID 4625) and `60106` (Windows Logon Success, Event ID 4624).
6. **Monitor alerts** — the Overview and Threat Hunting (dashboard event search by query) pages were used to review alert summaries, active agents, and events per rule.

## Example alerts observed

| Rule ID | Level | Description | Agent | MITRE ATT&CK (attack technique) |
|---|---|---|---|---|
| 5760 | 5 | sshd: authentication failed | ubuntu-target | T1110.001, T1021.004 |
| 5503 | 5 | PAM: User login failed | ubuntu-target | T1110.001 |
| 5557 | 5 | unix_chkpwd: Password check failed | ubuntu-target | T1110.001 |
| 5763 | 10 | sshd: brute force trying to get access to the system. Authentication failed | ubuntu-target | T1110 |
| 60122 | 5 | Logon Failure - Unknown user or bad password | windows-endpoint | — |
| 60106 | 3 | Windows Logon Success | windows-endpoint | — |

Rule `5763` is a Wazuh correlation rule: it triggers when rule `5760` appears at least 8 times within 120 seconds from the same source IP.

## Evidence

| File | Notes |
|---|---|
| [`screenshots/01-overview.png`](screenshots/01-overview.png) | Dashboard summary: 2 active agents, 24-hour alert distribution |
| [`screenshots/02-agents-active.png`](screenshots/02-agents-active.png) | Endpoint list: `ubuntu-target` and `windows-endpoint` with active status |
| [`screenshots/03-threat-hunting-overview.png`](screenshots/03-threat-hunting-overview.png) | Threat Hunting: total alerts, authentication failures, and MITRE ATT&CK technique distribution |
| [`evidence/agents-status.txt`](evidence/agents-status.txt) | Manager API output: ID, name, IP, status, version, and lastKeepAlive for all three agents |
| [`screenshots/04-windows-logon-failures.png`](screenshots/04-windows-logon-failures.png) | Filter `agent.name:windows-endpoint and rule.id:60122`: three Windows logon failures (Event ID 4625) |

## Notes and limitations

- The lab runs on a host-only network without internet access. Dashboard credentials are lab defaults and are not included in the repository.
- All VMs use a single manager (single-node); there is no cluster or high availability.
- A clock difference on one endpoint occurred after the VM was paused; the clock was corrected before the next test. In production, NTP (Network Time Protocol) synchronization must be monitored.
- The evidence in this folder focuses on SSH/PAM authentication logs and the Windows Security Event Log that are active by default. No custom rules were created; rules and levels follow the Wazuh ruleset.

## Scope

- All testing was performed only on the lab host-only network `192.168.56.0/24`.
- No credential data is stored in this repository.
- This folder documents a lab deployment, not a production deployment.
