# 🛡️ SOC Monitoring and Attack Simulation Lab
### ELK Stack + Nginx + DVWA + Kali Linux

A fully functional Security Operations Center (SOC) simulation environment built to replicate real-world cybersecurity monitoring, attack simulation, and threat detection across multiple system layers.

---

## 📸 Screenshots

> Kibana dashboards, detection rules, and live log analysis from real attack simulations.

| SSH Dashboard | Web Dashboard |
|---|---|
| ![SSH Dashboard](screenshots/ssh-dashboard.png) | ![Web Dashboard](screenshots/web-dashboard.png) |

| Alerts & Rules | Kibana Discover |
|---|---|
| ![Alerts](screenshots/alerts.png) | ![Discover](screenshots/discover.png) |

---

## 🎯 Objective

Build a practical SOC lab capable of:

- Collecting logs from multiple attack surfaces (SSH + Web)
- Simulating real attacks from Kali Linux
- Detecting malicious behavior using custom threshold-based rules
- Visualizing and analyzing threats through dedicated Kibana dashboards

---

## 🏗️ Architecture

```
Kali Linux (Attacker)
         │
         ├──── SSH Brute Force (Hydra) ──────────────────────────────┐
         │                                                           │
         └──── HTTP Attacks (Gobuster / SQLi / XSS) ─────────────┐   │
                                                                 │   │
                                                                                                            ▼     ▼
                                          ┌─────────────────────────────────┐
                                          │         Ubuntu Server           │
                                          │                                 │
                                          │  [Layer 1]  SSH Service         │
                                          │             └─ auth.log         │
                                          │                                 │
                                          │  [Layer 2]  Nginx (Rev. Proxy)  │
                                          │             └─ DVWA (Docker)    │
                                          │             └─ access.log       │
                                          └────────────┬────────────────────┘
                                                       │
                                                    Filebeat
                                                       │
                                               Elasticsearch
                                                       │
                                                    Kibana
                                                       │
                                               SOC Analyst
```

---

## 🧰 Stack

| Component | Version | Role |
|---|---|---|
| Ubuntu | 24.04 LTS | Host OS |
| Elasticsearch | 8.x | Log storage and indexing |
| Kibana | 8.x | Dashboards, alerts, investigation |
| Filebeat | 8.x | Log collection and shipping |
| Nginx | 1.24 | Reverse proxy + HTTP logging |
| DVWA | Docker | Vulnerable web application target |
| Kali Linux | 2024.x | Attacker machine |

---

## 🔐 Layer 1 — SSH Monitoring (System Layer)

### Attack Simulated
SSH brute force using **Hydra** from Kali Linux:
```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://TARGET_IP -t 4
```

### Log Source
```
/var/log/auth.log
```

### Detection Rules
| Rule | Logic |
|---|---|
| SSH Brute Force Detection | Threshold of repeated failed logins from same IP within time window |
| Suspicious Login Success | Successful authentication event following multiple failures |

### Dashboard Panels
- 📈 Failed login attempts over time
- 🌍 Top attacker IPs
- 🚨 Success vs failure ratio

---

## 🌐 Layer 2 — Web Monitoring (Application Layer)

### Setup
- **DVWA** deployed via Docker on port 8081
- **Nginx** configured as reverse proxy on port 80, forwarding to DVWA
- All HTTP traffic logged through Nginx

### Log Pipeline
```
Attacker → Nginx → DVWA
            │
         Filebeat → Elasticsearch → Kibana
```

### Attacks Simulated

**Directory Scanning (Gobuster):**
```bash
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt
```

**SQL Injection (manual):**
```bash
curl "http://TARGET_IP/dvwa/vulnerabilities/sqli/?id=1'+OR+1%3D1+--&Submit=Submit" \
     --cookie "PHPSESSID=YOUR_SESSION; security=low"
```

**XSS (manual):**
```bash
curl "http://TARGET_IP/dvwa/vulnerabilities/xss_r/?name=<script>alert(1)</script>" \
     --cookie "PHPSESSID=YOUR_SESSION; security=low"
```

### Detection Rules
| Rule | Query |
|---|---|
| Gobuster Detection | `user_agent.original: "gobuster/3.8"` |
| Scanning Behavior | `event.outcome: "failure"` + high threshold |
| High Request Rate | Abnormal traffic spike within time window |

### Dashboard Panels
- 📈 Requests over time
- 🌍 Top user agents (attack tools)
- 🚨 Failure rate
- 📋 Suspicious request table
- 🔔 Active alerts panel

---

## 🗺️ MITRE ATT&CK Mapping

| Attack | Tool | Technique | ID |
|---|---|---|---|
| SSH Brute Force | Hydra | Brute Force: Password Guessing | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) |
| Directory Scanning | Gobuster | Active Scanning: Wordlist Scanning | [T1595.003](https://attack.mitre.org/techniques/T1595/003/) |
| SQL Injection | Manual | Exploit Public-Facing Application | [T1190](https://attack.mitre.org/techniques/T1190/) |
| XSS | Manual | Command and Scripting: JavaScript | [T1059.007](https://attack.mitre.org/techniques/T1059/007/) |

---

## ⚙️ Setup & Installation

### Prerequisites
- Ubuntu 24.04 LTS
- Kali Linux (attacker VM on the same network)
- Docker installed
- Minimum 4GB RAM

### 1. Install ELK Stack
```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | \
  sudo tee /etc/apt/sources.list.d/elastic-8.x.list
sudo apt update && sudo apt install elasticsearch kibana filebeat nginx
```

### 2. Apply Configs
```bash
sudo cp configs/elasticsearch/elasticsearch.yml /etc/elasticsearch/
sudo cp configs/kibana/kibana.yml /etc/kibana/
sudo cp configs/filebeat/filebeat.yml /etc/filebeat/
sudo cp configs/nginx/default /etc/nginx/sites-enabled/
```

### 3. Deploy DVWA
```bash
sudo docker run -d \
  --name dvwa \
  -p 127.0.0.1:8081:80 \
  vulnerables/web-dvwa
```

### 4. Enable Filebeat Modules
```bash
sudo filebeat modules enable system nginx
sudo filebeat setup
```

### 5. Start All Services
```bash
sudo systemctl enable --now elasticsearch kibana filebeat nginx
```

### 6. Access Kibana
```
http://YOUR_SERVER_IP:5601
```

---

## 📁 Project Structure

```
SOC-ELK-Lab/
├── configs/
│   ├── elasticsearch/
│   │   └── elasticsearch.yml
│   ├── kibana/
│   │   └── kibana.yml
│   ├── filebeat/
│   │   └── filebeat.yml
│   └── nginx/
│       └── default
├── screenshots/
│   ├── ssh-dashboard.png
│   ├── web-dashboard.png
│   ├── alerts.png
│   ├── rules.png
│   └── discover.png
└── README.md
```

---

## 🧠 Key Concepts Learned

### Technical
- Reverse proxy enables centralized web logging across all HTTP traffic
- Structured vs raw logs — not all fields are indexed by default
- Threshold-based rules detect behavioral patterns, not just individual events
- Single-node Elasticsearch requires `number_of_replicas: 0` to stay healthy

### SOC Methodology
- Separation of monitoring layers: SSH (system-level) vs Web (application-level)
- Clear distinction between logs, alerts, and dashboards
- Analyst progression:
```
Logs → Events → Patterns → Alerts → Investigation
```

---

## 🔭 Future Improvements

- [ ] Add Windows event log ingestion (Winlogbeat)
- [ ] Integrate Logstash for advanced field extraction (`source.ip`, `url.query`)
- [ ] Add MITRE ATT&CK navigator export
- [ ] Expand with FTP or DNS monitoring as a third attack surface
- [ ] Deploy full stack using Docker Compose for portability
- [ ] Add automated incident response playbooks

---


