# 🛡️ SIEM & Log Analysis Fundamentals

## 📌 Executive Summary
This lab series covers the core mechanics of modern Security Information and Event Management (SIEM), log source integration, log analysis methodologies, and the detection engineering lifecycle. Understanding log normalization, correlation, and rule syntax is essential for identifying threats, building automated security pipelines, and engineering high-confidence detections in a SOC environment.

---

## 🎯 Objectives & Skills Verified
* **Log Architecture & Normalization:** Understanding log generation, structured vs. unstructured parsing, and centralized aggregation across Windows Event Logs, Syslog, and Network traffic.
* **SIEM Operations & Querying:** Filtering and analyzing telemetry using SIEM dashboards to identify suspicious host and network behavior.
* **Detection Engineering Lifecycle:** Translating threat intelligence and adversary tactics (MITRE ATT&CK) into actionable, high-precision detection logic.
* **Rule Syntax & Tuning:** Designing detection rules (Elasticsearch/YARA/Sigma patterns) and reducing operational noise through thresholding and false-positive minimization.

---

## 🔍 Module Breakdown & Key Takeaways

### 1. Introduction to Log Analysis
* **Core Concepts:** Evaluated logging mechanisms, retention policies, and centralized logging architectures (SIEM / Syslog / ELK stack).
* **Investigation Workflow:** Filtered raw events to isolate anomalies, such as abnormal process execution (`cmd.exe` / `powershell.exe` spawns) and unexpected outward connections.
* **Analysis Techniques:** Utilized pattern matching, frequency analysis (stacking), and time-delta correlations to detect malicious footprints.

### 2. Introduction to Detection Engineering
* **Engineering Mindset:** Shifted from reactive alert monitoring to proactive rule development based on adversary techniques (MITRE ATT&CK framework).
* **Detection Lifecycle:** 
  1. Threat Research & Telemetry Identification
  2. Rule Hypothesis Formulation
  3. Logic Writing & Local Testing
  4. False-Positive Tuning & Production Deployment
* **Metrics & Evaluation:** Focused on optimizing True Positive (TP) rates while minimizing False Positive (FP) fatigue for SOC analysts.

### 3. Detection Rules Development
* **Rule Logic:** Formulated detection queries targeting specific behavioral telemetry (e.g., process injection, persistence mechanisms, privilege escalation attempts).
* **Rule Structure:** Structured logic conditions using field-value pairs, wildcard operators, and logical booleans (`AND`, `OR`, `NOT`).
* **SIEM Integration:** Implemented detection patterns within Elastic Search, assessing query efficiency and execution performance over large dataset indices.

---

## 🚀 Practical Application to Portfolio Projects
The detection logic and log analysis principles covered in these labs directly inform my ongoing security tool development:
* **[URL-Sentinel](https://github.com/builtbyaqsa):** Application and container logging design to ensure structured output for SIEM ingestion.
* **[Phishing-Email-Analyzer](https://github.com/builtbyaqsa):** Header parsing techniques and security artifact extraction applied directly from log analysis fundamentals.
* **Upcoming Network Anomaly Detector:** Leveraging behavioral detection logic and time-series event correlation.

---

## 🏆 Completion Verification
* **Platform:** TryHackMe
* **Modules Completed:** 
  * `Intro to Log Analysis`
  * `Intro to Detection Engineering`
  * `Detection Rules Development`