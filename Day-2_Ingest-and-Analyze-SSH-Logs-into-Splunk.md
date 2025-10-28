# 🔐 SSH Log Analysis Using Splunk

## 🎯 Objective

The goal of this project is to analyze SSH authentication logs to detect and visualize:

* ✅ Successful logins (who connected, from where)
* ❌ Failed login attempts (possible brute-force or password-spraying)
* ⚠️ Multiple failed authentication attempts (indicators of brute-force)
* 🕵️ Connections without authentication (potential scanning or incomplete sessions)

By completing this project, I learned how to use **Splunk** to ingest SSH logs, run SPL queries, build dashboards, and generate security alerts — core skills for a **SOC Analyst** or **Security Engineer** role.

---

## 🧠 Skills Demonstrated

* Log ingestion and parsing
* SPL (Search Processing Language)
* Security monitoring and dashboard creation
* Detection of brute-force and scanning activities
* Splunk alert configuration
* SOC-style incident analysis and visualization

---

## ⚙️ Lab Setup and Prerequisites

1. **Splunk Installation:** Completed the “Splunk Installation Project.”
2. **Dataset:** Downloaded `ssh_log.json` (SSH authentication logs).
3. **Environment:**

   * OS: Parrot OS 6.12.32-amd64
   * Tool: Splunk Enterprise (Free or Trial version)

---

## 🧩 Step-by-Step Implementation

### **Step 1: Ingest and Parse Logs**

1. Log in to Splunk → *Apps* → *Search & Reporting*
2. Click **Add Data → Upload → ssh_log.json**
3. Set `sourcetype = _json`
4. Create a new index named **ssh_logs**
5. Verify fields extracted automatically:

   * `event_type` – (Successful / Failed / Multiple Failed / Connection Without Auth)
   * `auth_success` – true / false / null
   * `auth_attempts`
   * `id.orig_h` – Source IP
   * `id.resp_h` – Destination host

**Validation query:**

```spl
index=ssh_logs | stats count by event_type
```

---

### **Step 2: Analyze Failed Login Attempts**

Identify all failed logins:

```spl
index=ssh_logs event_type="Failed SSH Login"
| stats count by id.orig_h
```

Visualize the **Top 10 IPs** generating failed attempts (Bar Chart).
Helps identify potential **password-spray or brute-force sources**.

---

### **Step 3: Detect Multiple Failed Authentication Attempts (Brute-Force)**

```spl
index=ssh_logs event_type="Multiple Failed Authentication Attempts"
| stats count by id.orig_h, id.resp_h
```

* Highlight IPs with **more than 5 attempts** in 10 minutes.
* Create an **Alert**:

  * Condition: `count > 5`
  * Time window: 10 minutes
  * Action: Email / dashboard notification

---

### **Step 4: Track Successful Logins**

```spl
index=ssh_logs event_type="Successful SSH Login"
| stats count by id.orig_h, id.resp_h
```

Compare successful logins with previous failed attempts to detect **compromised credentials**.
Add a **dashboard panel** showing top source IPs for successful logins.

---

### **Step 5: Spot Suspicious Connections Without Authentication**

```spl
index=ssh_logs event_type="Connection Without Authentication"
| stats count by id.orig_h
```

Create a **timechart** to monitor unauthenticated SSH connections:

```spl
index=ssh_logs event_type="Connection Without Authentication"
| timechart count by id.orig_h
```

Repeated unauthenticated attempts often indicate **port scanning or SSH probing**.

---

## 📊 Dashboard Overview

Final Splunk Dashboard Panels:

1. Failed SSH Login Attempts (Top 10 IPs)
2. Multiple Failed Authentication Attempts (Brute Force)
3. Successful SSH Logins (Top Sources)
4. Unauthenticated SSH Connections Over Time
5. Alerts for High-Risk IPs


```markdown
![Dashboard Overview](./ss/overview.png)

---

## 🧾 Results & Insights

* Detected multiple brute-force attempts from specific IP ranges
* Visualized real-time login activity and anomalies
* Configured automated alerts for repeated authentication failures
* Learned how Splunk can be used for **threat hunting** and **log-based intrusion detection**

---

## 🧰 Tools & Technologies

| Category      | Tools Used                       |
| ------------- | -------------------------------- |
| SIEM          | Splunk Enterprise                |
| Data Format   | JSON (ssh_log.json)              |
| OS            | Parrot OS 6.12.32-amd64          |
| Visualization | Splunk Dashboards                |
| Language      | SPL (Search Processing Language) |

---

## 🧑‍💻 Author

**Sumedh More**
IT Engineering Student specializing in Cybersecurity & Cloud Security
🎯 Aspiring Security Analyst | Building real-world SOC projects
🔗 [LinkedIn](https://www.linkedin.com/in/sumedh-more-cybersecurityengineer) • [GitHub](https://github.com/SumedhMore123)

---

## 🏁 Conclusion

By the end of this project, I:

* Built dynamic dashboards to monitor SSH activity
* Identified brute-force and unauthorized connection attempts
* Configured Splunk alerts for proactive defense
* Strengthened my portfolio with a **SOC-level log analysis project**

---

## 📂 Repository Structure

```
Splunk-SSH-Log-Analysis/
├── documentation/
│   └── README.md
├── ssh_log.json
├── screenshots/
│   └── splunk_dashboard.png
└── alerts/
    └── ssh_bruteforce_alert.json
```
