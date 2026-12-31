# security-home-lab

Information security home lab covering three technical work areas:

1. **Centralized monitoring** with Wazuh (open-source SIEM platform with a manager, indexer, dashboard, and Linux/Windows agents).
2. **Incident response** for SSH brute force: detection, analysis, containment, verification, and reporting.
3. **Vulnerability management** with GVM/OpenVAS: scanning, prioritization, remediation, and rescan.

All activities run in an isolated VirtualBox lab. No real systems outside the lab are scanned or attacked. Passwords, private keys, and VM files are not included in this repository.

## Lab environment

| Role | VM | OS | vCPU / RAM | Host-only IP | NAT IP |
|---|---|---|---|---|---|
| Wazuh server (all-in-one) | `wazuh-server` | Amazon Linux 2023 (Wazuh v4.14.12 OVA, all-in-one) | 4 / 8 GB | 192.168.56.102 | 10.0.2.15 |
| Linux target | `ubuntu-server` | Ubuntu 26.04.1 LTS | 2 / 2 GB | 192.168.56.101 | - |
| Windows endpoint | `windows-11` | Windows 11 Home 10.0.26300 | 2 / 4 GB | 192.168.56.104 | 10.0.2.15 |
| Attacker / scanner | `kali-attacker` | Kali Linux 2026.4 | 2 / 4 GB | 192.168.56.103 | 10.0.2.15 |

- Hypervisor: VirtualBox 7.2.24 on a Windows 11 host.
- Lab network: VirtualBox Host-Only Ethernet Adapter `192.168.56.1/24` with DHCP server `192.168.56.100`.
- NAT adapters are used only for internet access (package and feed installation); lab traffic does not go through the Wi-Fi network.
- The `01-baseline` snapshot was created on all four VMs before lab changes, so the lab can be restored to its initial state.
- Wazuh agents are installed on `ubuntu-target` (ID 001) and `windows-endpoint` (ID 002); both are **active**.

## Projects

| Folder | Contents | Main evidence |
|---|---|---|
| [`01-wazuh-monitoring/`](01-wazuh-monitoring/README.md) | Wazuh deployment, Linux and Windows agent enrollment, alert monitoring, MITRE ATT&CK mapping | Dashboard screenshots, active agent list, Threat Hunting |
| [`02-incident-response/`](02-incident-response/README.md) | SSH brute force incident from Kali to the Ubuntu target: detection, analysis, containment, verification | [Incident report](02-incident-response/incident-report.md), Hydra log, Wazuh alert, containment evidence |
| [`03-vulnerability-management/`](03-vulnerability-management/README.md) | GVM/OpenVAS scan of the Ubuntu target, remediation of 2 Low findings, rescan to 0 findings | [Vulnerability report](03-vulnerability-management/vulnerability-report.md), GVM PDF/CSV reports, GSA screenshots |

## Lab activities

- Installing and configuring Wazuh agents on Linux (`.deb` package) and Windows (MSI), and enrolling them with the manager.
- Centralized log monitoring: SSH/PAM (Pluggable Authentication Modules) authentication on Ubuntu and Windows Security Event Log (Event IDs 4624/4625).
- Wazuh alert analysis: rule ID, level, source, destination, and mapping to MITRE ATT&CK techniques.
- Brute force incident detection and response: source log verification, ufw-based containment, and post-containment verification.
- Vulnerability management: scanning, grouping by severity (CVSS score), remediation, and verification by rescan.
- Documentation: incident report, vulnerability report, runbook, and ISO/IEC 27001:2022 control mapping.

## Glossary

| Term | Meaning in this project |
|---|---|
| Agent | Program on an endpoint that sends logs to the Wazuh manager |
| SIEM | Security Information and Event Management; centralized log collection, storage, and analysis |
| Correlation rule | Wazuh rule that raises a new alert based on multiple earlier events |
| MITRE ATT&CK | Knowledge base of adversary techniques; T1110 is Brute Force |
| Host-only | VirtualBox virtual network that connects VMs only to the host, with no internet access |
| NAT | Network Address Translation; VM adapter used for internet access, not for lab traffic |
| GVM / OpenVAS | Greenbone Vulnerability Management, the open-source vulnerability scanner used in the lab |
| GSA | Greenbone Security Assistant, the GVM web interface |
| GMP | Greenbone Management Protocol, the XML-based API used to control GVM |
| NVT | Network Vulnerability Test, a vulnerability test script from the GVM feed |
| Severity / CVSS | Finding severity score (0.0–10.0); Low = 0.1–3.9 |
| QoD | Quality of Detection, GVM's confidence level in a detection result |
| Unauthenticated scan | Scan without logging in to the target |
| ufw | Uncomplicated Firewall, the default Ubuntu firewall |
| NTP | Network Time Protocol, clock synchronization between systems |
| Runbook | Standard procedure for handling an incident |

## Repository structure

```text
security-home-lab/
├── README.md
├── 01-wazuh-monitoring/
│   ├── README.md
│   ├── evidence/
│   └── screenshots/
├── 02-incident-response/
│   ├── README.md
│   ├── incident-report.md
│   ├── evidence/
│   └── screenshots/
├── 03-vulnerability-management/
│   ├── README.md
│   ├── vulnerability-report.md
│   ├── evidence/
│   └── screenshots/
```

## Limitations and scope

- The lab uses a host-only network that is not reachable from the internet. Attacks and scans target only the lab's own `192.168.56.0/24`.
- Default lab credentials (for example the Wazuh dashboard account) are not included in this repository and must be changed before use in a real environment.
- All report timestamps use UTC to stay consistent with Wazuh logs.
- The ISO/IEC 27001 mapping is not a certification or compliance claim.
