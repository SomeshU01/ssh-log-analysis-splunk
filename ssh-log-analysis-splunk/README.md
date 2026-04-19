# 🔐 SSH Log Analysis using Splunk

## 📌 Project Overview

This project demonstrates how to analyze SSH authentication logs using Splunk to detect suspicious activities such as brute-force attacks, failed login attempts, and unauthorized access attempts.

## 🎯 Objectives

* Identify successful SSH logins (who, from where)
* Detect failed login attempts (brute-force attacks)
* Analyze multiple failed authentication attempts
* Monitor connections without authentication
* Build dashboards and alerts for SOC monitoring

---

## 🛠️ Tech Stack

* Splunk Enterprise / Splunk Free
* JSON Log Data
* SPL (Search Processing Language)

---

## 📂 Dataset

* File: `ssh_log.json`
* Format: JSON logs
* Fields:

  * `event_type`
  * `auth_success`
  * `auth_attempts`
  * `id.orig_h` (source IP)
  * `id.resp_h` (destination host)

---

## ⚙️ Setup Instructions

### Step 1: Install Splunk

Download and install Splunk from official website.

### Step 2: Upload Data

1. Go to **Search & Reporting**
2. Click **Add Data → Upload**
3. Upload `ssh_log.json`
4. Set:

   * Sourcetype: `_json`
   * Index: `ssh_logs`

---

## 🔍 SPL Queries

### 1. Validate Data

```
index=ssh_logs | stats count by event_type
```

### 2. Failed Login Attempts

```
index=ssh_logs event_type="Failed SSH Login"
| stats count by id.orig_h
| sort -count
| head 10
```

### 3. Brute Force Detection

```
index=ssh_logs event_type="Multiple Failed Authentication Attempts"
| stats count by id.orig_h, id.resp_h
```

### 4. Successful Logins

```
index=ssh_logs event_type="Successful SSH Login"
| stats count by id.orig_h, id.resp_h
```

### 5. Unauthenticated Connections

```
index=ssh_logs event_type="Connection Without Authentication"
| timechart count by id.orig_h
```

---

## 📊 Dashboards

* Failed login attempts (Bar Chart)
* Successful logins (Top IPs)
* Unauthenticated connections (Timechart)
* Brute-force attempts monitoring

---

## 🚨 Alerts Configuration

### Brute Force Alert

* Condition: More than 5 failed attempts
* Time Window: 10 minutes
* Trigger: Per Result

---

## 📸 Screenshots

(Add Splunk dashboards and search results screenshots here)

---

## 🧠 Key Learnings

* Log ingestion and parsing in Splunk
* Writing SPL queries
* Detecting brute-force attacks
* Building dashboards and alerts
* Real-world SOC Analyst workflow

---

## 💼 Use Case (Resume Ready)

This project simulates real SOC operations by monitoring SSH activity and detecting suspicious login behavior using SIEM (Splunk).

---

## ⭐ Future Improvements

* Integrate with real-time logs
* Add Geo-IP enrichment
* Automate alert responses

---

## 👨‍💻 Author

Somesh Uphad
