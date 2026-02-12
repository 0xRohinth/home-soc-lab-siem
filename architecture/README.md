# Logical Architecture

## Components

### VM1 – SIEM Core
- OpenSearch
- Dashboards
- Alerting Plugin
- Python Detection Engine
- PostgreSQL

### VM2 – Linux Endpoint
- Filebeat
- Syslog

### VM3 – Windows Endpoint
- Winlogbeat
- Sysmon
