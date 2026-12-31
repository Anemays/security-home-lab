# Incident Report — SSH Brute Force (INC-2026-12-30-01)

| Field | Value |
|---|---|
| Incident ID | INC-2026-12-30-01 |
| Date | 2026-12-30 (UTC) |
| Classification | Credential Access — Brute Force (MITRE T1110) |
| Severity | Medium — failed attempts, internal lab source |
| Status | Closed — detected, blocked, verified |
| Affected asset | `ubuntu-target` (192.168.56.101), account `ubuntu`, SSH service (22/tcp) |
| Attack source | `kali-attacker` (192.168.56.103) |

## 1. Executive summary

On 30 December 2026 between 21:32 and 21:34 UTC, the Kali Linux lab host performed an SSH brute force attack against `ubuntu-target` using Hydra v9.7 with 12 common password candidates. A total of 24 failed login attempts were recorded (two rounds), and no login succeeded. Wazuh detected the activity through rule `5763` (level 10, *sshd: brute force trying to get access to the system*), correlated from rule `5760`, and mapped it to MITRE ATT&CK technique T1110 (Brute Force).

Containment was applied on the target endpoint by enabling ufw and blocking all inbound connections from 192.168.56.103. Verification showed SSH connections from Kali became *filtered*, while admin access from the lab host continued normally.

The entire event took place on the lab host-only network and was a controlled simulation, not a production incident.

## 2. Timeline (UTC)

| Time (UTC) | Activity |
|---|---|
| 19:06 | Initial test: three wrong password attempts from the lab host (192.168.56.1) to Ubuntu and Windows. Wazuh recorded level 5 alerts (rules `5760`, `5503`, `60122`). |
| 21:32:12 | Kali runs Hydra: `hydra -l ubuntu -P /tmp/lab-wordlist.txt -t 4 -f ssh://192.168.56.101` (round 1, 12 password candidates). |
| 21:32:24 | Round 1 finishes: 12 failed attempts, 0 valid passwords. |
| 21:33:13 | Wazuh triggers rule `5763` level 10 from `ubuntu-target`: SSH brute force from 192.168.56.103. |
| 21:33:44 | Round 2 is run after the Ubuntu clock is corrected to align with Wazuh. |
| 21:33:57 | Round 2 finishes: 12 failed attempts, 0 valid passwords. |
| 21:34:42 | Rule `5763` triggers again (round 2). |
| 21:34:58 | Ubuntu log verification: 24 total failed passwords from 192.168.56.103, 0 successful logins (12 logged at 19:22 while the endpoint clock was still skewed, 12 logged at 21:34 after the clock was corrected). |
| 21:39:51 | Containment: ufw is enabled with a DENY rule for 192.168.56.103. |
| 21:39:51–21:40:00 | Verification: SSH connections from Kali time out, `nmap` shows `22/tcp filtered`, admin SSH from the host still works. |

## 3. Detection

- **Detection source:** Wazuh agent `001` (`ubuntu-target`) sends `sshd` and PAM logs through journald to the manager.
- **Triggered rules:**
  - `5760` (level 5) — `sshd: authentication failed`, raised for each failed password attempt.
  - `5763` (level 10) — correlation rule: `if_matched_sid` 5760, `frequency="8"`, `timeframe="120"`, `same_source_ip`, MITRE `T1110`.
- **Evidence:** two `5763` events at 21:33:13.828 UTC and 21:34:42.346 UTC with `agent.name = ubuntu-target` and `data.srcip = 192.168.56.103` (see `evidence/wazuh-alert-5763.json` and the Threat Hunting screenshot).

## 4. Analysis

- **Endpoint log:** `journalctl -u ssh` on `ubuntu-target` recorded 24 lines of `Failed password for ubuntu from 192.168.56.103` (12 at 19:22 and 12 at 21:34 endpoint time) and 0 `Accepted` lines from that address. See `evidence/endpoint-ssh-log.txt`.
- **Attack characteristics:** many consecutive password attempts in a short period from one source IP to one account, using Hydra (`-t 4 -f`).
- **Result:** Hydra reported `0 valid password found`. No indication of account compromise or configuration change was found in the logs examined; lateral movement was not assessed because the lab has only a few hosts.
- **Technical note:** the `-f` parameter stops the attack when a valid password is found; since none matched, all 12 candidates were tried in each round.

## 5. Containment

Applied on `ubuntu-target`:

```text
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
sudo ufw insert 1 deny from 192.168.56.103 to any
sudo ufw --force enable
```

Final status (`ufw status numbered`):

```text
[ 1] Anywhere                   DENY IN     192.168.56.103             # Block Hydra brute-force source
[ 2] 22/tcp                     ALLOW IN    192.168.56.0/24            # Lab SSH host-only
```

Verification results (see `evidence/containment-verification.txt`):

- TCP connections to 192.168.56.101:22 from Kali fail/time out.
- `nmap -Pn -p 22 192.168.56.101` from Kali shows `22/tcp filtered ssh`.
- Admin SSH from the lab host (192.168.56.1) still works.
- The Wazuh agent remains connected to the manager (active status).

## 6. Eradication and recovery

- No successful login was found, so there is no indication of account or system takeover. Emergency password resets and reinstallation were not required based on the available evidence.
- The block rule for 192.168.56.103 was kept as a temporary preventive measure for the duration of the lab.
- The SSH service remains available to the management subnet `192.168.56.0/24`; admin access was not disrupted.

## 7. Recommendations

1. Disable SSH password authentication (`PasswordAuthentication no`) and use key-based authentication.
2. Apply rate limiting or fail2ban to limit repeated login attempts.
3. Forward level ≥ 10 alerts (rule `5763`) to notifications or a ticket queue so they are handled quickly.
4. Restrict SSH access to the management subnet only (already applied in the lab).
5. Ensure time synchronization (NTP) runs on all endpoints so log timelines are consistent.
6. For production, review the password policy and apply MFA to administrative access.

## 8. Evidence

| File | Notes |
|---|---|
| [`evidence/hydra-bruteforce.txt`](evidence/hydra-bruteforce.txt) | Hydra output for round 2: 12 attempts, 0 valid passwords (24 total attempts from the endpoint log) |
| [`evidence/endpoint-ssh-log.txt`](evidence/endpoint-ssh-log.txt) | `journalctl -u ssh` excerpt: 24 `Failed password` entries from 192.168.56.103, 0 `Accepted`; note on the clock difference in the first batch |
| [`evidence/wazuh-alert-5763.json`](evidence/wazuh-alert-5763.json) | Wazuh rule 5763 alert excerpt (timestamp, agent, srcip, MITRE) |
| [`evidence/containment-verification.txt`](evidence/containment-verification.txt) | ufw status, test results from Kali, and admin access check |
| [`screenshots/01-wazuh-bruteforce-alert.png`](screenshots/01-wazuh-bruteforce-alert.png) | Wazuh Threat Hunting filtered by `rule.id:5763` |

## 9. Lessons learned

- The Wazuh correlation rule (`5763`) effectively turns many low-level alerts into one level 10 alert suitable for escalation.
- Clock differences between endpoints can make log correlation harder; this was found during testing and the Ubuntu clock was corrected before the second round.
- Firewall-based containment must always be verified from both the attacker side and the legitimate user side.
