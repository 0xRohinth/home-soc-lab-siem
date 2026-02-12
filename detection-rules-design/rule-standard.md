rule_id: BRUTE_FORCE_LINUX
name: Linux SSH Brute Force Detection
description: Detects multiple failed SSH logins from same IP
author: Rohinth Rathna
version: 1.0
log_source: linux-auth
mitre_technique: T1110
severity: 3
time_window: 5m
condition:
  field: event.action
  equals: "failed-login"
threshold:
  group_by: source.ip
  count: 5
