# Splunk Basics – HTTP Log Analysis

## 🎯 Objective

The goal of this project is to **analyze HTTP network logs** using Splunk and identify:

* Top web endpoints generating traffic
* Server and client errors (4xx, 5xx)
* Suspicious or automated user agents (e.g., bots, scanners)
* Large file transfers that may indicate data exfiltration

By completing this lab, you’ll gain hands-on experience analyzing HTTP logs like a SOC analyst using **Splunk SPL (Search Processing Language)**.

---

## ⚙️ Lab Setup

### ✅ Requirements

* **Splunk**: Installed and running (from previous setup)
* **Log File**: `synthetic_zeek_http.json` (Zeek-style JSON logs)
* **Data Source**: HTTP traffic data

### 🧩 Steps to Upload HTTP Log File

1. Open **Splunk Web** → navigate to
   `Settings → Add Data`
2. Choose **Upload** → select `synthetic_zeek_http.json`
3. Configure:

   * **Source Type:** `json` (or custom `zeek:http`)
   * **Index:** `http_lab` (or `main` if preferred)
4. Complete upload and click **Start Searching** to verify indexing.

---

## 🔍 Lab Tasks

### ✅ Task 1: Top 10 Endpoints Generating Web Traffic

Find which client IPs (`id.orig_h`) generated the most requests.

```spl
index=http_lab sourcetype="json"
| stats count by "id.orig_h"
| sort -count
| head 10
```

**Goal:** Identify top talkers in the HTTP network.
**Use Case:** Detect scanning hosts or high-volume clients.

---

### ✅ Task 2: Count the Number of Server Errors (5xx)

Detect the total count of **server-side failures**.

```spl
index=http_lab sourcetype="json" status_code>=500 status_code<600
| stats count as server_errors
```

**Goal:** Identify potential issues in web server configuration or malicious requests causing overload.
**Expected Output:** Total number of server errors (`5xx` responses).

---

### ✅ Task 3: Identify User-Agents Linked to Scripted Attacks

Look for known malicious or automated clients.

```spl
index=http_lab sourcetype="json" user_agent IN ("sqlmap/1.5.1", "curl/7.68.0", "python-requests/2.25.1", "botnet-checker/1.0")
| stats count by user_agent
```

**Goal:** Detect tools like `sqlmap`, `curl`, or `python-requests` used for automation or reconnaissance.
**Use Case:** Helps SOC teams flag suspicious behavior or web scanners.

---

### ✅ Task 4: Find Large File Transfers (> 500 KB)

Detect unusually large responses which could indicate **data exfiltration** or **bulk file downloads**.

```spl
index=http_lab sourcetype="json" resp_body_len>500000
| table ts "id.orig_h" "id.resp_h" uri resp_body_len
| sort -resp_body_len
```

**Goal:** Identify potential data leaks or abnormal file transfers.
**Use Case:** Detect insiders or attackers moving large data out of the network.

---

## 📸 Submission

1. Screenshot of query and output for **Task 1** ![Task 1 Output](ss/top.png)
2. Screenshot of query and output for **Task 3** ![Task 1 Output](ss/agent.png)
3. Screenshot of query and output for **Task 3** ![Task 1 Output](ss/agentu.png)
4. Screenshot of query and output for **Task 4** ![Task 1 Output](ss/size.png)
---

## 🧠 Key Learning Outcomes

* Learned to **analyze HTTP traffic logs** using Splunk.
* Identified **malicious indicators** (bot traffic, errors, large transfers).
* Developed **data-driven visualization** and investigation workflow.
* Strengthened understanding of **HTTP behavior patterns** from a cybersecurity perspective.

---

**Author:** *Sumedh More*
**Project:** *Day-5 — Splunk Basics: HTTP Log Analysis*
**Category:** *Cybersecurity | Threat Hunting | Network Log Analysis*
