# redteam-vs-blueteam-lab

A hands-on security lab documenting a full Red Team vs Blue Team simulation across three rounds — before hardening, the hardening itself, and after hardening. Built to demonstrate empirical security thinking: not just theory, but measurable before/after impact.

> **Disclaimer:** All attacks were performed exclusively against virtual machines I own, in an isolated local lab. No external systems were targeted. Tools used for educational and portfolio purposes only.

---

## What this project demonstrates

- Recon and attack techniques on an unhardened Linux system
- Systematic hardening using Ansible (SSH keys, Fail2ban, UFW, AppArmor)
- The same attack re-run post-hardening, with documented failure modes
- Real-time detection with Wazuh — custom rules alerting on attack patterns as they happen
- Blue Team thinking: runbooks, checklists, log analysis, threat modeling

The goal is not to show attack commands — it's to show the **difference they make**, and how a defender thinks about closing that gap.

---

## Lab Architecture

```
┌─────────────────────┐          ┌──────────────────────────┐
│   Kali Linux (VM2)  │          │  Ubuntu 22.04 (VM1)      │
│   Red Team / Attack │ ───────► │  Target + Wazuh Agent    │
│                     │          │  192.168.x.x             │
└─────────────────────┘          └──────────┬───────────────┘
                                             │ agent → manager
                                  ┌──────────▼───────────────┐
                                  │  Wazuh Manager (VM3)     │
                                  │  SIEM / Alert console    │
                                  └──────────────────────────┘
         Host-only network (isolated, no internet access)
```

> Start here: [`environment/threat-model.md`](environment/threat-model.md) — attacker profile, assumptions, and scope. Read before the rounds.

---

## Round Structure

### Round 1 — Attack on Unhardened System

**Objective:** Establish a baseline. What can an attacker learn and do against a default Ubuntu install?

Tools used:
- `nmap` — port scanning, service fingerprinting, OS detection
- `hydra` — SSH brute-force against default credentials
- `nikto` — web service scanning (if applicable)

**Documented outcomes:** open ports, discovered services, successful brute-force, information leakage.

→ See [`rounds/round1-pre-hardening/findings.md`](rounds/round1-pre-hardening/findings.md)

---

### Round 2 — Hardening with Ansible

**Objective:** Apply a reproducible hardening baseline to VM1. No manual changes — everything is codified.

Hardening applied:
| Control | Implementation |
|---|---|
| SSH root login disabled | `PermitRootLogin no` in sshd_config |
| Password auth disabled | SSH keys only |
| Brute-force protection | Fail2ban with aggressive thresholds |
| Firewall | UFW — deny all inbound except SSH |
| Process isolation | AppArmor profiles enforced |
| Detection agent | Wazuh Agent installed and enrolled |

Variables (ports, users, thresholds) are centralized in `ansible/group_vars/all.yml` — no hardcoding in roles.

→ See [`ansible/playbooks/hardening.yml`](ansible/playbooks/hardening.yml)

---

### Round 3 — Same Attack, After Hardening + Wazuh Watching

**Objective:** Re-run the Round 1 attack and document what fails, why, and what Wazuh detected in real time.

**Documented outcomes:** blocked SSH brute-force (Fail2ban ban + `/var/log/auth.log` evidence), reduced attack surface, failed credential reuse, Wazuh alerts firing on attack patterns.

→ See [`rounds/round3-post-hardening/findings.md`](rounds/round3-post-hardening/findings.md)  
→ See [`rounds/round3-post-hardening/wazuh-alerts.md`](rounds/round3-post-hardening/wazuh-alerts.md)

---

## Repository Structure

```
redteam-vs-blueteam-lab/
│
├── environment/
│   ├── diagram.png              # Network topology
│   ├── lab-setup.md             # VM config, network mode, OS versions
│   ├── vm-specs.md              # Hardware specs (anonymized IPs)
│   ├── baseline-state.md        # What the target looks like before any changes
│   └── threat-model.md          # Attacker profile, goals, assumptions — read first
│
├── ansible/
│   ├── inventory.ini
│   ├── group_vars/
│   │   └── all.yml              # Central variables: ports, users, thresholds
│   ├── playbooks/
│   │   └── hardening.yml        # Full hardening playbook
│   └── roles/
│       ├── ssh-hardening/
│       ├── fail2ban/
│       ├── firewall/
│       └── wazuh-agent/         # Installs and enrolls the Wazuh agent
│
├── wazuh/
│   ├── setup.md                 # How to stand up Wazuh Manager
│   ├── custom-rules/
│   │   └── ssh-bruteforce.xml   # Custom detection rule for Hydra-style attacks
│   └── alerts-examples/         # Screenshots of alerts firing during Round 3
│
├── rounds/
│   ├── round1-pre-hardening/
│   │   ├── findings.md
│   │   ├── nmap-scan.txt
│   │   ├── hydra-results.txt
│   │   └── screenshots/
│   ├── round2-hardening/
│   │   ├── changes-applied.md
│   │   ├── ansible-run-log.txt
│   │   └── screenshots/
│   └── round3-post-hardening/
│       ├── findings.md
│       ├── nmap-scan.txt
│       ├── hydra-results.txt
│       ├── auth-log-excerpt.txt
│       ├── wazuh-alerts.md      # What Wazuh detected, alert IDs, timeline
│       └── screenshots/
│
├── runbooks/
│   ├── ssh-bruteforce-response.md   # Step-by-step IR for SSH brute-force
│   ├── hardening-checklist.md       # CIS Benchmark-style checklist
│   └── lessons-learned.md           # What surprised me, what I'd do differently
│
└── docs/
    └── methodology.md           # Why these tools, why this order
```

---

## Tech Stack

| Category | Tools |
|---|---|
| Attack platform | Kali Linux |
| Target platform | Ubuntu 22.04 LTS |
| Recon | Nmap |
| Credential attacks | Hydra |
| Web scanning | Nikto |
| Exploitation (optional) | Metasploit Framework |
| Infrastructure as Code | Ansible |
| Intrusion prevention | Fail2ban |
| Firewall | UFW / nftables |
| Mandatory access control | AppArmor |
| SIEM / Detection | Wazuh |
| Virtualization | VirtualBox |

---

## Key Findings (Summary)

| Attack vector | Round 1 (pre-hardening) | Round 3 (post-hardening) |
|---|---|---|
| SSH port exposed | Open, default port | Open, non-default port |
| Root login via SSH | Allowed | Blocked |
| Password brute-force | Succeeded | IP banned by Fail2ban after N attempts |
| Service fingerprinting | Full version info exposed | Minimal banner |
| Unnecessary services | Multiple open ports | Reduced to minimum |
| Detection | None | Wazuh alert within seconds of first attempt |

Full details with logs and screenshots in each `rounds/` directory.

---

## Wazuh: Custom Detection Rules

The `wazuh/custom-rules/ssh-bruteforce.xml` rule detects rapid sequential SSH failures from a single source — the pattern Hydra produces. This goes beyond the default Wazuh ruleset: it's tuned to the specific attack signature observed in Round 1.

This is where Blue Team thinking becomes visible: not just "Wazuh is running" but "here is the rule, here is why the threshold is set to X, here is the alert it produced."

→ See [`wazuh/custom-rules/`](wazuh/custom-rules/) and [`rounds/round3-post-hardening/wazuh-alerts.md`](rounds/round3-post-hardening/wazuh-alerts.md)

---

## What I Learned

- Ansible makes hardening **auditable** — anyone can read the playbook and know exactly what changed, and `group_vars` keeps configuration in one place
- Fail2ban logs are the clearest proof that an attack happened and was blocked — better than any screenshot
- Writing a custom Wazuh rule forces you to understand the attack pattern at the log level, not just the tool level
- The threat model shapes everything: knowing the assumed attacker helps prioritize which controls actually matter
- "Secure by default" is a myth on stock Ubuntu — the delta between Round 1 and Round 3 is significant

→ Full reflection in [`runbooks/lessons-learned.md`](runbooks/lessons-learned.md)

---

## Running the Lab Yourself

> Requires VirtualBox, Ansible, and a running Wazuh Manager instance.

```bash
# 1. Review baseline state (no playbook needed — documented in environment/)
cat environment/baseline-state.md

# 2. Run Round 1 attacks from Kali, document results

# 3. Apply hardening + enroll Wazuh agent
ansible-playbook -i ansible/inventory.ini ansible/playbooks/hardening.yml

# 4. Re-run attacks, observe Wazuh alerts, compare results
```

See [`environment/lab-setup.md`](environment/lab-setup.md) for full VM setup instructions and [`wazuh/setup.md`](wazuh/setup.md) for Wazuh Manager setup.

---

## Author

Built as a portfolio project to demonstrate practical security engineering skills — attack awareness, systematic defense, infrastructure-as-code discipline, and real-time detection engineering.
