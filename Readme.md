# SOC Incident Detection & Investigation using Splunk

## 📌 Project Overview

This project demonstrates hands-on experience in Security Operations Center (SOC)
workflows using Splunk SIEM. The focus is on log analysis, alert investigation,
incident triage, and security event correlation using Windows Security logs.

The project was built in a controlled lab environment using a combination of
local system logs and Splunk sample data to simulate real-world SOC scenarios.

---

## 🎯 Objectives

- Analyze Windows authentication and security logs
- Detect brute-force login attempts and suspicious access behavior
- Identify privilege escalation events
- Create alerts and dashboards for real-time SOC monitoring
- Practice incident investigation and documentation

---

## 🛠 Tools & Technologies

- **SIEM:** Splunk
- **Log Source:** Windows Security Event Logs
- **Operating System:** Windows
- **Techniques:** Log correlation, time-based analysis, frequency thresholds

---

## 🔍 Detection Use-Cases Implemented

### 1️⃣ Brute-Force Login Detection

- Monitored repeated failed login attempts (Event ID 4625)
- Applied frequency and time-based thresholds
- Classified alerts based on severity and behavior analysis

### 2️⃣ Successful Login Correlation

- Correlated failed and successful login events (Event ID 4624)
- Identified high-risk scenarios where login succeeded after multiple failures

### 3️⃣ Off-Hours Login Monitoring

- Detected user logins outside normal business hours
- Validated alerts using user behavior and account type

### 4️⃣ Privilege Escalation Detection

- Monitored special privilege assignment events (Event ID 4672)
- Identified potential misuse of administrative privileges

---

## 🚨 Alerts & Dashboards

- Created scheduled Splunk alerts for authentication anomalies
- Built dashboards to visualize failed logins, off-hours access, and privilege activity
- Used dashboards to support quick triage and investigation

---

## 🧠 Incident Response Workflow

1. Alert triggered by detection rule
2. Initial triage and log validation
3. Source IP and account analysis
4. Correlation across authentication and privilege logs
5. Severity classification and escalation decision
6. Incident documentation

---

## 🧩 MITRE ATT&CK Mapping

- **Brute Force:** T1110
- **Privilege Escalation:** TA0004

---

## 🧪 Lab Environment & Data

- Detection logic validated using simulated failed login attempts
- Splunk sample Windows logs used to test high-volume SOC scenarios
- All analysis performed in a controlled lab environment

---

## 📌 Key Takeaways

- Practical understanding of SOC Analyst L1 responsibilities
- Experience in SIEM-based log analysis and alert triage
- Ability to distinguish false positives from real security incidents
- Strong foundation for entry-level SOC analyst roles

---
