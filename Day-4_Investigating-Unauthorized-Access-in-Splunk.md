# Investigating Unauthorized Access in Splunk

## 🎯 Objective

The goal of this project is to **investigate unauthorized access attempts** on a Linux server using Splunk.
Through this lab, you will learn how to:

* Ingest and parse Auditd (Linux security) logs.
* Identify successful and failed access attempts.
* Detect suspicious user activity.
* Use Splunk Search Processing Language (SPL) to answer investigation questions.

---

## ⚙️ Lab Setup and Prerequisites

Before starting this project:

1. Complete **Splunk Installation and Setup** (from Day-1 project).
2. Download the log file: **Linux_UnAuthorized_Auditd_logs.json**
3. Open your Splunk instance and navigate to:

   ```
   Apps → Search & Reporting
   ```
4. Click **Add Data → Upload** and select the JSON file.
5. Set:

   * **Sourcetype**: `_json`
   * **Index**: `main`
   * **Host**: `Unauthorised access`
6. Click **Start Searching** once the data is indexed.

---

## 🧪 Step-by-Step Investigation

### 🔹 Task 1: Verify Data Ingestion

Run the following query to confirm that events are indexed properly:

```spl
source="Linux_UnAuthorized_Auditd_logs.json" host="Unauthorised access" index="main" sourcetype="_json"
| stats count by event_type
```

✅ **Expected Output:** A table showing the count of each event type (`USER_LOGIN`, `USER_ACCT`, `USER_END`, `AVC_DENIED`, etc.)

---

### 🔹 Task 2: Identify Total Number of Successful Events

To find how many success events occurred in this log file:

```spl
source="Linux_UnAuthorized_Auditd_logs.json" host="Unauthorised access" index="main" sourcetype="_json" result="success"
| stats count AS "Total Successful Events"
```

✅ **Answer:** Displays total number of successful access events.
![Screenshot](./ss/success.png)
---

### 🔹 Task 3: Find the Most Common Event Type

To identify which event occurred most frequently:

```spl
source="Linux_UnAuthorized_Auditd_logs.json" host="Unauthorised access" index="main" sourcetype="_json"
| top event_type
```

✅ **Answer:** Returns the most common `event_type` (e.g., `USER_END` or `USER_ACCT`).
![Screenshot](./ss/common.png)
---

### 🔹 Task 4: Investigate User UID = 1010 (jaimin_pathak)

We will now analyze the user activity for UID `1010`.

#### Step 1: Check All Events by UID

```spl
source="Linux_UnAuthorized_Auditd_logs.json" host="Unauthorised access" index="main" sourcetype="_json"
| where uid=1010
| stats count by event_type
```

✅ **Goal:** See which actions the user performed (login, end session, denied access, etc.)

#### Step 2: Find File Path Accessed Twice

Since there’s no explicit username field, we use `process` to track accessed paths:

```spl
source="Linux_UnAuthorized_Auditd_logs.json" host="Unauthorised access" index="main" sourcetype="_json"
| where uid=1010
| stats count by process
| where count=2
```

✅ **Answer:** Displays the process (or file path) that was accessed **twice** by the same UID.
![Screenshot](./ss/path.png)
---

### 🔹 Task 5: Detect Unauthorized Attempts

To detect any denied actions:

```spl
source="Linux_UnAuthorized_Auditd_logs.json" host="Unauthorised access" index="main" sourcetype="_json" event_type="AVC_DENIED"
| stats count by uid, process
```

✅ **Goal:** Identify which users/processes triggered denial events (potential unauthorized access attempts).

---

## ✅ Conclusion

By the end of this project, you have:

* Parsed and analyzed **Linux Auditd logs**.
* Identified users and processes involved in unauthorized access.
* Used **Splunk SPL queries** to extract actionable insights.
* Built a foundation for real-world **SOC investigations** involving Linux systems.

This project demonstrates your ability to **detect, analyze, and visualize suspicious activities** using Splunk — an essential skill for any Security Analyst or SOC Engineer.

---

**Author:** *Sumedh More*
**Project:** *Day-4 — Splunk Basics: Investigating Unauthorized Access*
**Category:** *Cybersecurity | Log Analysis | SOC Automation*
