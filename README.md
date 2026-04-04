# 🔐 Enterprise SOC Home Lab — Parabellum

> A fully operational Security Operations Centre lab built on enterprise hardware,
> used for hands-on practice in threat detection, incident response, Active Directory
> security, and purple team exercises.

![Proxmox](https://img.shields.io/badge/Proxmox-8.4.17-black?style=flat&logo=proxmox)
![Wazuh](https://img.shields.io/badge/Wazuh-4.12.0-black?style=flat)
![pfSense](https://img.shields.io/badge/pfSense-Community_Edition-black?style=flat)
![Windows Server](https://img.shields.io/badge/Windows_Server-2022-black?style=flat&logo=windows)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-Attack_Node-black?style=flat&logo=kalilinux)

---

## 📐 Network Architecture

```
                        INTERNET
                            |
              [MikroTik RB2011 — 192.168.88.x]
                            |
         [pfSense Firewall — WAN: 192.168.88.215]
                            |
          __________________|__________________
          |                 |                 |
     10.0.1.0/24       10.0.2.0/24      10.0.3.0/24
     LAN (Servers)       DMZ             LAB (Clients)
          |                 |                 |
     DC01 (10.0.1.102)  Metasploitable2   WS01 (10.0.1.106)
     Wazuh (10.0.1.111) (10.0.2.110)     Windows 10 Pro
                          Kali Linux
```

### pfSense — Interface Assignments
![pfSense Interfaces](screenshots/04-pfsense-interfaces.png)

> Four isolated network segments: WAN, LAN (servers), DMZ (attack targets), LAB (clients).
> Each segment has dedicated firewall rules controlling all inter-segment traffic.

---

## 🖥️ Hardware & Hypervisor

| Component | Specs |
|-----------|-------|
| **Server** | Dell R720 — Node: Parabellum |
| **CPU** | 24 x Intel Xeon E5-2640 @ 2.50GHz (2 Sockets) |
| **RAM** | 110.07 GiB |
| **OS Storage** | 300GB SAS (system and original VM storage) |
| **VM Storage** | 1TB SSD added for performance and expanded capacity |
| **Hypervisor** | Proxmox VE 8.4.17 |
| **Kernel** | Linux 6.8.12-20-pve |
| **Boot Mode** | EFI |

### Proxmox — Node Summary
![Proxmox Summary](screenshots/01-proxmox-node-summary.png)

> Note: The 300GB SAS system drive reached capacity as the lab grew.
> A 1TB SSD was added as dedicated VM storage to resolve this and
> support additional VMs — a deliberate infrastructure decision, not an oversight.

### Proxmox — 1TB SSD Storage (vm_storage)
![VM Storage SSD](screenshots/01b-proxmox-vm-storage-ssd.png)

> vm_storage: 1.01TB directory storage — 11.45% used (115.21 GB of 1.01 TB).
> Added to expand VM capacity and offload storage from the SAS system drive.

### Proxmox — Network Bridge Configuration
![Proxmox Network](screenshots/02-proxmox-network-bridges.png)

> Four Linux bridges: vmbr0 (WAN 192.168.88.100/24), vmbr1 (LAN),
> vmbr2 (DMZ), vmbr3 (LAB) — each mapped to a dedicated physical NIC.

---

## 📦 Virtual Machines

| VM ID | Name | OS | IP Address | Role |
|-------|------|----|------------|------|
| 100 | pfSense | pfSense CE | 192.168.88.215 (WAN) | Firewall & Router |
| 101 | aegisq-crypto | Linux | — | Crypto/research node |
| 102 | aegisq-web | Linux | — | Web services node |
| 104 | WS-DC01 | Windows Server 2022 | 10.0.1.102 | Domain Controller (lab.local) |
| 106 | ws01 | Windows 10 Pro | 10.0.1.106 | Domain-joined endpoint |
| 109 | metasploitable | Linux | 10.0.2.110 | Vulnerable target (DMZ) |
| 110 | Wazuh | Ubuntu Server | 10.0.1.111 | SIEM Server |

---

## 🔥 pfSense — Firewall Rules

### WAN Rules
![pfSense WAN Rules](screenshots/06-pfsense-wan-rules.png)

> WAN rules permit Kali Linux attack traffic into the DMZ and allow ICMP from
> the MikroTik router. All other inbound traffic is blocked by default.

### LAN Rules
![pfSense LAN Rules](screenshots/05-pfsense-lan-rules.png)

> LAN rules include two syslog forwarding rules to Wazuh (UDP 514) ensuring
> all network events are captured by the SIEM in real time.

---

## 🪟 Active Directory — lab.local

### Domain Controller: DC01 (10.0.1.102)
- **OS:** Windows Server 2022 Standard Evaluation
- **Domain:** lab.local
- **Roles:** AD DS, DNS, DHCP

### Organisational Unit Structure
![Active Directory](screenshots/07-active-directory-users.png)

| OU / Container | Purpose |
|---------------|---------|
| Admins | Domain administrator accounts |
| ComputerOUs | Organised computer objects |
| Security Groups | Role-based access groups |
| Servers | Server computer objects |
| Service Accounts | Application and service accounts |
| Staff | Standard user accounts |
| Users | Default user container |

---

## 📊 Wazuh SIEM

### Deployment
- **Server:** Ubuntu Server — 10.0.1.111
- **Version:** Wazuh v4.12.0
- **Agents:** DC01 (Active), WS01 (Active)

### Live Dashboard — Alerts Overview
![Wazuh Security Events](screenshots/09-wazuh-security-events.png)

> 1,855+ alerts captured in last 24 hours across 2 active agents.
> 266 medium severity events and 1,589 low severity events actively monitored.

### All Agents — Live Status
![Wazuh Agents](screenshots/10-wazuh-agents-overview.png)

> Agent 001 — DC01 (10.0.1.102) — Windows Server 2022 — Active — v4.12.0
> Agent 002 — WS01 (10.0.1.106) — Windows 10 Pro — Active — v4.12.0

### DC01 Agent — Detailed Telemetry
![Wazuh Agent DC01](screenshots/08-wazuh-agent-dc01.png)

> MITRE ATT&CK coverage: Defense Evasion (82), Privilege Escalation (82),
> Initial Access (81), Persistence (81), Impact (1).
> PCI DSS compliance monitoring active.

---

## ⚔️ Attack Exercises Practised

| Attack | Tool | Detection | MITRE Tactic |
|--------|------|-----------|--------------|
| SSH Brute Force | Hydra | Wazuh Rule 5763 — Event ID 4625 | Credential Access |
| Port Scanning | Nmap | Wazuh network alerts | Discovery |
| Metasploit Exploitation | Metasploit | Process anomaly alerts | Execution |
| vsftpd Backdoor | Metasploit | Custom rule — MITRE T1190 | Initial Access |
| Kerberoasting | Impacket | Event ID 4769 — TGS requests | Credential Access |
| Pass-the-Hash | Mimikatz | Event ID 4648 | Lateral Movement |

---

## 🛡️ Custom Detection Rules

### vsftpd Backdoor — MITRE ATT&CK T1190
When Wazuh did not detect the vsftpd backdoor exploit by default, I analysed
the raw logs, identified the pattern, wrote a custom detection rule, and mapped
it to MITRE ATT&CK T1190 (Exploit Public-Facing Application).

```xml
<group name="custom,exploit,">
  <rule id="100001" level="12">
    <if_group>syslog</if_group>
    <match>vsftpd</match>
    <description>vsftpd backdoor exploitation attempt - MITRE T1190</description>
    <mitre>
      <id>T1190</id>
    </mitre>
    <group>attack,exploit,</group>
  </rule>
</group>
```

---

## 📁 Incident Reports

| # | Title | Severity | Status |
|---|-------|----------|--------|
| [IR-001](incident-reports/IR-001-brute-force.md) | SSH Brute Force — Detection & Response | Medium | Completed |
| [IR-002](incident-reports/IR-002-vsftpd-exploit.md) | vsftpd Backdoor Exploitation | High | Completed |
| IR-003 | Kerberoasting Attack — AD Analysis | High | In Progress |

---

## 🎯 Skills Demonstrated

- Enterprise virtualisation with Proxmox VE 8.4.17
- Infrastructure scaling — identifying capacity constraints and expanding storage
- Multi-interface network segmentation with pfSense (WAN/LAN/DMZ/LAB)
- Firewall rule design and inter-VLAN traffic control
- Active Directory deployment, OU design, and GPO configuration
- SIEM deployment and agent management with Wazuh
- Custom detection rule authoring with MITRE ATT&CK mapping
- Purple team exercises — attack simulation and detection validation
- Incident analysis, triage, and structured report writing
- Sysmon deployment for deep endpoint visibility

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| Hypervisor | Proxmox VE 8.4.17 |
| Firewall | pfSense Community Edition |
| SIEM | Wazuh 4.12.0 |
| Identity | Active Directory, Windows Server 2022 |
| Endpoint Logging | Sysmon |
| Attack Platform | Kali Linux, Metasploit Framework |
| Vulnerable Target | Metasploitable2 |
| Network Routing | MikroTik RB2011 |
| OS | Ubuntu Server 24, Windows 10 Pro, Windows Server 2022 |

---

## 📜 Certifications

- ✅ TryHackMe — Cyber Security 101
- ✅ TryHackMe — Pre-Security
- 🔄 CompTIA Security+ *(in progress)*

---

## 📫 Contact

**Nasalifya Simbeye** · Lusaka, Zambia
nasalifya@outlook.com · [LinkedIn](https://linkedin.com/in/nasalifyasimbeye)

## 🔗 Also See
- [NAegisQ — Quantum-Resistant Banking Framework](https://github.com/nasalifya/naegisq)
