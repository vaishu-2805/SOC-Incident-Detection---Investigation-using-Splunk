# Splunk Alert – Multiple Failed Login Attempts

## Alert Description

This alert detects multiple failed login attempts from the same source IP within
a short time window, which may indicate a brute-force attack.

---

## Alert Configuration

**SIEM Tool:** Splunk  
**Alert Type:** Scheduled  
**Run Frequency:** Every 5 minutes  
**Severity:** Medium  
**Trigger Condition:** If result count > 0

---

## Detection Query

```spl
index=* EventCode=4625
| stats count by src_ip
| where count > 5
```
