# 02 — Incident Response: SSH Brute Force

Scenario: simulated SSH brute force attack from `kali-attacker` (192.168.56.103) to `ubuntu-target` (192.168.56.101), from Wazuh detection through containment and verification.

## Summary of results

- **Attack:** Hydra v9.7 (brute force tool), 12 common password candidates per round, 2 rounds (24 attempts), `0 valid password found`.
- **Detection:** Wazuh rule `5763` (level 10, MITRE ATT&CK technique T1110 Brute Force) triggered twice (21:33:13 and 21:34:42 UTC); correlation rule from `5760` (≥8 failures in 120 seconds from the same IP).
- **Analysis:** `journalctl -u ssh` confirms 24 failed passwords from 192.168.56.103 and 0 successful logins.
- **Containment:** ufw (Ubuntu firewall) on `ubuntu-target` blocks all connections from 192.168.56.103; admin SSH from the `192.168.56.0/24` subnet still works.
- **Verification:** connections from Kali time out, `nmap` (port scanner) shows `22/tcp filtered`, and the Wazuh agent stays active.

## Folder contents

| File | Notes |
|---|---|
| [`incident-report.md`](incident-report.md) | Full report: summary, UTC timeline, detection, analysis, containment, recommendations, lessons learned |
| [`screenshots/01-wazuh-bruteforce-alert.png`](screenshots/01-wazuh-bruteforce-alert.png) | Wazuh Threat Hunting filtered by `rule.id:5763` (2 hits) |
| [`evidence/hydra-bruteforce.txt`](evidence/hydra-bruteforce.txt) | Hydra output for round 2 (12 attempts, no valid credentials); 24 total attempts are recorded in the endpoint log |
| [`evidence/endpoint-ssh-log.txt`](evidence/endpoint-ssh-log.txt) | `journalctl -u ssh` excerpt: 24 failures from 192.168.56.103, 0 successful logins |
| [`evidence/wazuh-alert-5763.json`](evidence/wazuh-alert-5763.json) | Wazuh rule 5763 alert excerpt |
| [`evidence/containment-verification.txt`](evidence/containment-verification.txt) | ufw status and post-containment verification results |

## Scope

- All testing was performed on the lab host-only network `192.168.56.0/24` and was a controlled simulation, not a production incident.
- The wordlist contained only common passwords and did not include the actual lab password.
- No credential data is stored in this repository.
