# Splunk SOC Dashboard – Authentication & Privilege Monitoring

## Overview

This dashboard was created as part of a SOC Analyst L1 lab project to visualize
authentication-based security events and privilege-related activities using Splunk.

The goal of this dashboard is to help SOC analysts quickly identify:

- Brute-force login attempts
- Off-hours login activity
- Privilege escalation indicators

---

## Dashboard Panels

### 1. Failed Login Attempts (Brute Force Detection)

This panel displays repeated failed authentication attempts grouped by source IP.

**Detection Logic:**

- Windows Security Event ID: 4625
- Frequency-based analysis to identify abnormal login behavior

**SOC Use-Case:**
Helps identify potential brute-force or credential-stuffing attacks.

---

### 2. Off-Hours Login Activity

This panel highlights successful login events occurring outside normal business hours.

**Detection Logic:**

- Windows Security Event ID: 4624
- Time-based filtering (before 8 AM or after 7 PM)

**SOC Use-Case:**
Detects suspicious access that may indicate compromised credentials.

---

### 3. Privilege Escalation Monitoring

This panel monitors accounts receiving special privileges.

**Detection Logic:**

- Windows Security Event ID: 4672

**SOC Use-Case:**
Identifies potential privilege escalation or misuse of administrative rights.

---

## Analyst Notes

- Dashboard is designed for real-time SOC visibility.
- Detection logic was tested using simulated and sample Windows security logs.
- Thresholds can be tuned based on organization size and baseline behavior.
