# Network Type:

- Host-Only Adapter in Oracle VM VirtualBox
- No internet exposure
- Internal isolated SOC environment

| VM        | Role                | IP            |
| ---- | :-----: | ---- |
| SIEM Core | OpenSearch + Engine | 192.168.56.10 |
| Linux     | Log Source          | 192.168.56.20 |
| Windows   | Log Source          | 192.168.56.30 |