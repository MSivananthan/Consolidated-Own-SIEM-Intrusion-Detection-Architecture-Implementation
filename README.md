# Consolidated-Own-SIEM-Intrusion-Detection-Architecture-Implementation

## 1. Architecture Overview (Defense-in-Depth)

This architecture runs on a **Windows Host Environment** (acting as the virtualization host) and separates the centralized **Wazuh SIEM Server & Management Console** from the isolated **Virtualized Security Lab & Testbed**. It demonstrates a layered defense-in-depth workflow specifically targeting **SQL Injection** detection.

```text
+-----------------------------------------------------------------------------------+
|                    WINDOWS HOST ENVIRONMENT (Host OS / Hypervisor)                |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  |                  WAZUH SIEM SERVER & MANAGEMENT CONSOLE                     |  |
|  |                                                                             |  |
|  |  [Wazuh Manager / Server] ──▶ [Use Cases & Alerting Rules] ──▶ [Dashboard]  |  |
|  |        (SIEM Core)             (Centralized Correlation)       (Security UI)|  |
|  +---------------------------------------------▲-------------------------------+  |
|                                                │                                  |
|                         3: Suspicious Pattern Match Sent to Wazuh                 |
|                         (Log Forwarding / Syslog & Agent Telemetry)               |
|                                                │                                  |
|  +---------------------------------------------+-------------------------------+  |
|  |                    VIRTUALIZED SECURITY LAB & TESTBED                       |  |
|  |  +-----------------------------------------------------------------------+  |  |
|  |  |                  NAT / Internal Lab Virtual Network                   |  |  |
|  |  |                                                                       |  |  |
|  |  |  [Kali Linux VM] ──1: SQLi Attack (HTTP/NAT)──▶ +------------------+  |  |  |
|  |  |    (Attacker)                                   |    Snort NIDS    |  |  |  |
|  |  |                  [2] Packet Traffic Monitoring  | +--------------+ |  |  |  |
|  |  |                                                 | | ModSecurity  | |  |  |  |
|  |  |                                                 | |     WAF      | |  |  |  |
|  |  |                                                 | | +----------+ | |  |  |  |
|  |  |                                                 | | |   DVWA   | | |  |  |  |
|  |  |                                                 | | |(PHP/MySQL| | |  |  |  |
|  |  |                                                 | | +----------+ | |  |  |  |
|  |  |                                                 | +--------------+ |  |  |  |
|  |  |                                                 +------------------+  |  |  |
|  |  +-----------------------------------------------------------------------+  |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+

```

### Core Components

* **Windows Host Environment:** The underlying operating system and hypervisor (e.g., VirtualBox, VMware, or Hyper-V) hosting both the Wazuh SIEM stack and the virtualized lab network.
* **Wazuh SIEM Server & Management Console:**
* *Wazuh Manager / Server (SIEM Core):* Handles ingestion, decoding, and management.
* *Use Cases & Alerting Rules Engine:* Performs centralized event correlation and matches incoming telemetry against detection rules.
* *Wazuh Security Dashboard:* Displays real-time alerts, trends, and security posture metrics for analyst triage.


* **Kali Linux VM (Attacker Machine):** Resides inside the NAT/Internal lab network to launch simulated SQL Injection attacks via HTTP requests.
* **Snort NIDS (Network Layer):** Monitors incoming network packet traffic for known attack signatures.
* **ModSecurity WAF (Application Layer):** Sits directly in front of the web application to perform HTTP payload inspection and rule-based WAF filtering.
* **DVWA (Target Web Application):** Hosts the Damn Vulnerable Web Application (PHP & MySQL) as the protected target server.



---

## 2. Workflow Sequence

1. **Attack Simulation:** The Kali Linux VM initiates a SQL Injection attack via HTTP requests through the NAT/Internal virtual network targeting the DVWA server.
2. **Real-Time Inspection:** Snort NIDS monitors network packet traffic for signatures, while ModSecurity WAF inspects the HTTP payloads for malicious SQLi patterns.
3. **SIEM Alerting & Correlation:** Suspicious pattern matches are forwarded to Wazuh SIEM via syslog or agent telemetry, triggering use cases and generating security alerts on the Wazuh Security Dashboard.



---

## 3. Connectivity Matrix & Comments

| Source | Destination | Protocol / Port | Data Flow | Connectivity Comment |
| --- | --- | --- | --- | --- |
| **Kali Linux VM** | **DVWA (via ModSecurity)** | HTTP / `80` (TCP) | SQLi attack payload | Routed inside the isolated NAT / Internal lab virtual network so attacks never leak to the external network. |
| **NAT / Internal Network** | **Snort NIDS** | Mirrored / Local NIC | Network packets | Snort listens on the target interface (or promiscuous/SPAN mode) to inspect raw packets before/as they reach the web server. |
| **Snort NIDS** | **ModSecurity WAF** | HTTP / `80` (TCP) | Inspected HTTP traffic | ModSecurity operates as a reverse proxy (or Apache/Nginx module) directly wrapping DVWA to inspect Layer 7 HTTP payloads. |
| **ModSecurity WAF** | **DVWA (PHP & MySQL)** | Local / Internal | Filtered web requests | Passes legitimate requests to DVWA and blocks or logs malicious SQLi attempts (depending on whether it runs in `DetectionOnly` or `On` mode). |
| **Target Lab VM (Wazuh Agent)** | **Wazuh Manager (Windows Host)** | TCP / `1515` | Agent enrollment | One-time port for registering the Linux lab VM's Wazuh agent with the Wazuh Manager. Ensure Windows Firewall allows this port. |
| **Snort NIDS & ModSecurity WAF** | **Wazuh Manager (Rules Engine)** | TCP / `1514` (Agent) or UDP/TCP `514` (Syslog) | Alerts & audit logs | Streams `/var/log/snort/alert` and `/var/log/modsec_audit.log` from the virtualized testbed up to the Windows Host Wazuh SIEM. |
| **Wazuh Manager** | **Wazuh Security Dashboard** | HTTPS / `443` (TCP) | Correlated alerts | Accessed via browser on the Windows Host (e.g., `https://localhost` or the Wazuh VM/container IP) to review triggered use cases.

 |

---

## 4. Step-by-Step Implementation Guide

### Step 1: Configure the Windows Host & Virtual Network

1. Install your hypervisor (e.g., VirtualBox or VMware Workstation) on the **Windows Host OS**.
2. Create an isolated **NAT Network** or **Internal Network** (e.g., `192.168.100.0/24`) for the **Virtualized Security Lab & Testbed**.
3. If running Wazuh on the Windows Host (via Docker Desktop/WSL2), ensure the virtual machines can reach the Windows Host gateway IP and open inbound **Windows Defender Firewall** rules for TCP ports `1514`, `1515`, and `514`.
4. Assign static IPs to the VMs:
* **Kali Linux VM:** `192.168.100.10`
* **Target Server VM (DVWA + ModSecurity + Snort):** `192.168.100.20`



### Step 2: Deploy Wazuh SIEM on the Windows Host

1. Deploy Wazuh Manager, Indexer, and Dashboard on your Windows Host (recommended via the official **Wazuh Docker single-node** stack in WSL2/Docker Desktop, or a dedicated Wazuh VM bridged to the lab network).
```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.9.0
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d

```


2. Verify access to the **Wazuh Security Dashboard** at `https://localhost` (default credentials: `admin` / `SecretPassword`).

### Step 3: Deploy DVWA (PHP & MySQL) on the Target VM

1. On the Ubuntu Target Server VM, install Apache, PHP, and MariaDB/MySQL (or deploy DVWA via Docker and map it behind Apache/ModSecurity):
```bash
sudo apt update && sudo apt install -y apache2 mariadb-server php php-mysqli php-gd libapache2-mod-php

```


2. Download and configure DVWA in `/var/www/html/dvwa`, create the MySQL database/user, and update `config/config.inc.php`.
3. Confirm DVWA loads at `[http://192.168.100.20/dvwa](http://192.168.100.20/dvwa)` and set the security level to **Low**.

### Step 4: Configure ModSecurity WAF (HTTP Payload Inspection)

1. Install the Apache ModSecurity module and the OWASP Core Rule Set (CRS):
```bash
sudo apt install -y libapache2-mod-security2 modsecurity-crs

```


2. Enable the ModSecurity configuration:
```bash
sudo cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
sudo nano /etc/modsecurity/modsecurity.conf

```


3. Set `SecRuleEngine DetectionOnly` (to log SQLi attacks without blocking them, ideal for monitoring demos) or `SecRuleEngine On` (to actively block and log them). Ensure audit logging is enabled:
```text
SecAuditEngine RelevantOnly
SecAuditLog /var/log/apache2/modsec_audit.log

```


4. Restart Apache:
```bash
sudo a2enmod security2
sudo systemctl restart apache2

```



### Step 5: Configure Snort NIDS (Packet Traffic Monitoring)

1. Install Snort on the Target VM:
```bash
sudo apt install -y snort

```


2. Configure `HOME_NET` as `192.168.100.0/24` in `/etc/snort/snort.conf`.
3. Add a custom SQL Injection detection rule to `/etc/snort/rules/local.rules`:
```text
alert tcp any any -> $HOME_NET 80 (msg:"SQL Injection Attempt Detected - UNION/OR"; content:"OR"; nocase; content:"1"; nocase; pcre:"/(\%27|\')(\s|\+)*(OR|or)(\s|\+)*(\%27|\')?1(\%27|\')?=(\%27|\')?1/i"; sid:1000010; rev:1;)

```


4. Test the config and start Snort in daemon alert mode:
```bash
sudo snort -T -c /etc/snort/snort.conf
sudo snort -A full -q -c /etc/snort/snort.conf -i <INTERFACE> -D

```



### Step 6: Forward Snort & ModSecurity Telemetry to Wazuh

1. Install the **Wazuh Agent** on the Target VM pointing to your Windows Host / Wazuh Manager IP (`<WAZUH_IP>`):
```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.0-1_amd64.deb
sudo WAZUH_MANAGER='<WAZUH_IP>' dpkg -i ./wazuh-agent_4.9.0-1_amd64.deb

```


2. Edit `/var/ossec/etc/ossec.conf` on the Target VM and add `<localfile>` blocks for **both** Snort and ModSecurity:
```xml
<localfile>
  <log_format>snort-full</log_format>
  <location>/var/log/snort/alert</location>
</localfile>

<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/modsec_audit.log</location>
</localfile>

```


3. Enable and restart the Wazuh Agent:
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl restart wazuh-agent

```



### Step 7: Execute the SQL Injection Attack & Verify Alerts

1. From the **Kali Linux VM**, open `[http://192.168.100.20/dvwa](http://192.168.100.20/dvwa)`, navigate to **SQL Injection**, and submit a payload such as:
```sql
' OR '1'='1

```


2. On the **Target VM**, confirm both defense layers logged the event:
```bash
sudo tail -n 10 /var/log/snort/alert
sudo tail -n 20 /var/log/apache2/modsec_audit.log

```


3. Open the **Wazuh Security Dashboard** (`https://localhost`) on the Windows Host, navigate to **Threat Hunting / Security Events**, and filter for `ids`, `web`, or `modsecurity` to observe the correlated SQL Injection alerts.

---

## 5. Quick Verification Commands

```bash
# Test connectivity from Target VM to Wazuh Manager on Windows Host
nc -zv <WAZUH_IP> 1514 1515

# Verify Snort NIDS is actively listening
ps aux | grep snort

# Verify Apache & ModSecurity module are loaded
apache2ctl -M | grep security

# Check Wazuh Agent status and connection logs
sudo systemctl status wazuh-agent
sudo tail -n 30 /var/ossec/logs/ossec.log

```

