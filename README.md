# 🛡️ SOC Lab: Detecting SSH Brute Force & Privilege Escalation with Wazuh

This project demonstrates a complete attack lifecycle simulation against a Linux target, monitored and detected by **Wazuh SIEM**. It covers the stages of Initial Access, Compromise Confirmation, and Privilege Escalation using native Wazuh rules.

## 🏗️ Architecture
- **Attacker:** Kali Linux (`192.168.165.138`)
- **Victim:** Ubuntu Server + Wazuh Agent (`192.168.165.133`)
- **SIEM Manager:** Wazuh Manager (Ubuntu Server)

## ⚔️ Attack Scenario & Detection Timeline

### Phase 1: Initial Access Attempt (Brute Force)
The attacker initiates an SSH brute-force attack using `hydra` to guess valid credentials.

![Hydra Attack](01_attack_hydra_bruteforce.png)

**Detection:** Wazuh identifies the pattern of repeated failed logins within a short timeframe. The alert severity is automatically elevated to **Level 10**, indicating a high-confidence automated attack rather than human error.

![Brute Force Alert](02_detection_wazuh_high_severity_alert.png)

---

### Phase 2: Successful Compromise
Despite detection, the attacker successfully authenticates using valid credentials (simulated compromise).

**Evidence:** Wazuh logs the successful authentication event via Rule ID `5715`. Note the source IP matching the attacker's machine.

![SSH Success](03_compromise_ssh_auth_success.png)

Immediately after login, PAM opens an active session for the user (Rule ID `5501`). This confirms that the attacker now has interactive shell access to the system.

![PAM Session Opened](04_active_session_pam_opened.png)

---

### Phase 3: Privilege Escalation
Once inside the system, the attacker attempts to escalate privileges from standard user to root using `sudo`.

**Action:** Executing `sudo whoami` returns `root`, confirming privilege escalation success.

![Sudo Command](05_privilege_escalation_sudo_root.png)

**Detection:** Wazuh captures this sensitive administrative activity in the logs, allowing analysts to trace post-exploitation actions.

![Sudo Log](06_detection_sudo_activity_logged.png)

---

## 💡 Key Takeaways for SOC Analysts
1.  **Pattern Recognition > Single Events:** A single failed login is noise; 50+ failures in one minute is an attack (Level 10 Alert). Context is key.
2.  **Correlation Proves Compromise:** Seeing "SSH Success" alone isn't enough. Correlating it with previous "Failed Attempts" from the same IP proves a targeted breach.
3.  **Monitor Admin Actions:** Logging `sudo` usage is critical for detecting lateral movement and privilege escalation early in the incident response process.

## 🛠️ Tools Used
- **Nmap:** Network reconnaissance.
- **Hydra:** Password cracking tool.
- **Wazuh:** SIEM/SOC monitoring platform.
- **Kali Linux:** Penetration testing distribution.
