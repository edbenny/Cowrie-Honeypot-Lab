# Cowrie Honeypot Lab

This project demonstrates the deployment of a containerized SSH honeypot to observe, collect, and analyze real-world attack activity in a controlled lab environment. The lab focuses on capturing attacker behavior, authentication attempts, and post-compromise actions to support defensive monitoring and detection development.

The honeypot environment was designed to simulate an exposed SSH service while forwarding all collected telemetry into an ELK stack for centralized logging and analysis.

All activity was conducted in an isolated lab for educational and defensive purposes only.

---

## Lab Architecture

**Components:**
- **Cowrie SSH Honeypot** – Simulated vulnerable SSH service
- **Elasticsearch** – Log indexing and storage
- **Kibana** – Visualization and analysis of attack activity
- **Filebeat** – Log shipper forwarding Cowrie logs to Elasticsearch
- **Docker & Docker Compose** – Container orchestration

**Data Flow:**
- External SSH connections → Cowrie Honeypot  
- Cowrie logs → Filebeat → Elasticsearch  
- Elasticsearch data → Kibana dashboards  

---

## Key Objectives

- Simulate exposure of an SSH service to capture attacker behavior
- Collect authentication attempts, commands, and malware activity
- Centralize logs using an ELK stack
- Analyze attack patterns for defensive insight
- Build a reproducible, containerized security lab

---

## Technologies Used

- Cowrie SSH Honeypot
- Docker & Docker Compose
- Elasticsearch
- Kibana
- Filebeat
- Linux

---

## Project Structure

Cowrie-Honeypot-Lab/
├── docker-compose.yml
├── cowrie/
│ └── cowrie.cfg
├── filebeat/
│ └── filebeat.yml
├── README.md
└── .gitignore

    
        +-------------------+
        |  Cowrie Honeypot  |
        |   (SSH Service)   |
        +---------+---------+
                  |
                  v
        +-------------------+
        |    Filebeat       |
        |  (Log Forwarder)  |
        +---------+---------+
                  |
                  v
        +-------------------+
        |  Elasticsearch    |
        |  + Kibana Dashboards|
        +-------------------+


> Log files and Docker data volumes are intentionally excluded to keep the repository clean, secure, and reproducible.

---

## Security & Defensive Focus

- SSH brute-force and credential abuse observation
- Attacker command execution analysis
- Malware download attempts
- Centralized log ingestion and visualization
- Defensive visibility into real-world attack behavior

---

## Disclaimer

This project was conducted strictly for educational and defensive learning purposes in a controlled lab environment. No unauthorized systems were targeted, and no malicious activity was directed toward real-world infrastructure.
