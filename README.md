# SOC Lab SIEM – OpenSearch + Custom Detection Engine

## Overview

This project is a learning-focused Security Information and Event Management (SIEM) lab built inside a VirtualBox environment.

It simulates a small Security Operations Center (SOC) using:

- OpenSearch for log analytics
- Custom Python-based detection engine
- MITRE ATT&CK–mapped detection rules
- PostgreSQL for incident tracking
- Linux and Windows endpoints for attack simulation

This project is designed to develop hands-on SOC analyst and detection engineering skills.

---
## Objectives

- Build a working SIEM architecture from scratch 
- Understand log ingestion pipelines
- Design detection rules professionally
- Map detections to MITRE ATT&CK
- Simulate real-world attacks
- Practice alert triage and incident response

---
## Architecture Overview
High-Level Components:

- SIEM Core VM
- Linux Endpoint
- Windows Endpoint
- Custom Detection Engine
- Incident Database

(Architecture diagram will be added in Phase 1)

---
##  Technology Stack

| Component        | Technology            |
| ---------------- | --------------------- |
| Hypervisor       | Oracle VM VirtualBox  |
| Search Engine    | OpenSearch            |
| Dashboard        | OpenSearch Dashboards |
| Database         | PostgreSQL            |
| Detection Engine | Python 3              |
| Threat Framework | MITRE ATT&CK          |

---
## Detection Engineering Philosophy

This project emphasizes:

- Structured rule design 
- Standardized severity model
- MITRE mapping
- Correlation-based detections
- SOC workflow simulation

---
## Roadmap

- Phase 0 – Architecture & Rule Standards 
- Phase 1 – Infrastructure Setup
- Phase 2 – Log Ingestion
- Phase 3 – Detection Engine Development
- Phase 4 – Red Team Simulation
- Phase 5 – Dashboards & Incident Workflow

---
## Learning Goals

- ECS normalization
- Correlation logic
- Alert lifecycle management
- Threat hunting queries
- Incident documentation

---
## Disclaimer

This lab environment is isolated and built for educational purposes only.