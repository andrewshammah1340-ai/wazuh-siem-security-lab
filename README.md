
# Wazuh SIEM Home Lab
### Threat Detection, Endpoint Monitoring & Vulnerability Management

**Project:** Hands-on cybersecurity home lab | **Date:** December 2026

## Overview

I built a two-VM Linux security monitoring environment using Wazuh to practice core security operations tasks: endpoint enrollment, log analysis, file integrity monitoring, alert triage, vulnerability assessment, and patch management. All testing occurred on my own lab systems.

![Wazuh overview showing one active endpoint, findings and MITRE ATT&CK tactics](01-siem-overview.png)

## Lab architecture

```text
macOS host — UTM (ARM64), shared virtual network
    |
    +-- Ubuntu endpoint (Linux 2) — Wazuh agent 5.0.0
    |   Collects logs, file changes and software inventory
    |                      |
    |                      v
    +-- Ubuntu SIEM VM — Wazuh manager, indexer and dashboard
        Centralized analysis, alerts and vulnerability review
```

| Component | Purpose |
|---|---|
| UTM / QEMU | Virtualization |
| Ubuntu 26.04.1 LTS (endpoint) | Monitored Linux system |
| Wazuh 5.0.0 | SIEM and endpoint security monitoring |
| Bash, systemctl, APT, Snap | Linux administration and package management |
| MITRE ATT&CK, CVE, CVSS | Alert classification and vulnerability prioritization |

## 1. Network connectivity and endpoint enrollment

I configured the VMs on a shared virtual network after troubleshooting an initial connectivity issue. A subsequent four-packet ping from the endpoint to the SIEM VM returned all four packets with 0% packet loss. I enrolled the Ubuntu endpoint and verified its active status in the Wazuh dashboard (agent ID 001).

![Successful four-packet connectivity test](02-network-connectivity.png)

![Ubuntu endpoint active in Wazuh](03-active-agent.png)

## 2. Authentication testing and alert triage

I generated controlled failed authentication events by clearing the cached sudo authentication and intentionally entering an incorrect password three times.

```bash
sudo -k
sudo whoami
```

![Three failed sudo authentication attempts](04-failed-authentication.png)

I reviewed the dashboard findings and MITRE ATT&CK tactic classifications, including privilege escalation, persistence and credential access. I also reviewed a high-severity sudo-related alert associated with a scheduled maintenance command. The context suggested a potentially benign event, rather than proof of compromise.

The overview showed 1 high, 1 medium, 7 low and 10 informational findings in the displayed 24-hour window. These counts are security-event findings, not the vulnerability inventory counts described below. The terminal screenshot documents the failed authentication test; a separate individual authentication finding screenshot is not included.

## 3. File integrity monitoring (FIM)

I created a test directory and file on the monitored endpoint:

```bash
sudo mkdir -p /opt/security-lab
sudo touch /opt/security-lab/test.txt
```

I added this entry within the existing syscheck section of the endpoint's /var/ossec/etc/ossec.conf:

```xml
<directories realtime="yes">/opt/security-lab</directories>
```

![Custom real-time file integrity monitoring configuration](05-fim-configuration.png)

After restarting the agent and allowing the baseline to initialize, I simulated an unexpected file change:

```bash
sudo systemctl restart wazuh-agent
echo "Unauthorized change detected" | sudo tee -a /opt/security-lab/test.txt
```

The FIM dashboard displayed monitored system files. The Findings tab recorded a medium-severity file modification event from Ubuntu-endpoint, confirming that the custom monitoring test produced a finding.

![File integrity monitoring dashboard](06-fim-dashboard.png)

![Medium-severity file modification finding from agent 001](07-file-modification-alert.png)

## 4. Vulnerability assessment and prioritization

The Wazuh vulnerability dashboard showed the following baseline counts:

| Classification | Records |
|---|---:|
| Critical | 215 |
| High | 3,012 |
| Medium | 3,274 |
| Low | 595 |
| Pending evaluation | 3,026 |
| **Total** | **10,122** |

These are scanner inventory records, including pending evaluations and potentially multiple package associations, not a count of unique, independently confirmed exploitable vulnerabilities.

![Vulnerability inventory by severity](08-vulnerability-dashboard.png)

I investigated a kernel-related finding labeled CVE-2026-99896 in the lab, with a reported CVSS 4.0 base score of 9.2 and a scanner-reported fixed version of 0:7.0.0-48. I compared the reported affected package version against the running kernel and installed kernel packages.

![Kernel CVE details as reported by the lab scanner](09-critical-cve-analysis.png)

```bash
uname -r
dpkg -l | grep linux-image
```

![Running kernel and installed kernel packages](10-kernel-investigation.png)

The endpoint was running 7.0.0-56-generic, but an older 7.0.0-30.30 unsigned kernel package remained installed. A simulated APT removal proposed installing a signed package of the same older version, so I did not perform that removal. This reinforced the importance of checking dependencies and retaining a safe rollback path rather than blindly removing packages.

```bash
sudo apt update
apt list --upgradable
```

![Package update availability and simulated removal output](11-package-update-review.png)

## 5. Firefox patch management

The baseline inventory included 66 Firefox-related records. I checked the installed Snap version, refreshed Firefox, and verified the upgrade.

```bash
snap list firefox
sudo snap refresh firefox
```

| Observation | Version | Snap revision |
|---|---|---:|
| Before | 154.0-1 | 8762 |
| After | 162.0.1-1 | 9371 |

![Firefox update successfully completed](12-firefox-patching.png)

I identified the retained older revision as disabled, removed that specific revision, and verified the remaining installation:

```bash
snap list --all firefox
sudo snap remove firefox --revision=8762
snap list --all firefox
```

The revision number is specific to this lab; do not reuse it blindly on another machine.

![Old disabled Firefox revision removed; only the newer revision remains](13-outdated-version-removal.png)

**Verification status:** The Firefox update and removal of the old revision were confirmed locally. The Wazuh dashboard still showed the previous 66 Firefox records at the last captured inventory view; a fresh post-remediation inventory reconciliation was not confirmed. No claim is made that all 66 records or any specific number of vulnerabilities were resolved.

## Results and lessons learned

- Successfully enrolled and monitored one Linux endpoint in Wazuh.
- Generated authentication failures and practiced security alert triage.
- Configured custom real-time FIM and observed a medium-severity file change finding.
- Reviewed vulnerability severity, CVSS, running kernel versus installed packages, and proposed dependency changes.
- Updated Firefox and verified removal of the superseded disabled revision.
- Learned why scanner findings require context and post-remediation validation.

## Next steps

- Synchronize VM clocks (the screenshots show a date mismatch between the SIEM VM and endpoint).
- Recheck Wazuh inventory after agent synchronization and document the actual post-patch result.
- Continue reviewing remaining package findings and practice additional controlled detections.

