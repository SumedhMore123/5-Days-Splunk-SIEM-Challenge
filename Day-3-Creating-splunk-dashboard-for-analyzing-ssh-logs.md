O# 📊 Creating Splunk Dashboard for Analyzing SSH Logs

## 🎯 Objective

This documentation explains how I created my **first Splunk dashboard** to analyze SSH authentication logs. The goal was to visualize authentication trends, detect brute-force attempts, and identify unauthorized access using clear and interactive panels.

---

## 🧩 Task 0: Setting up Time Range

**Purpose:** Ensure all dashboard panels use a shared time filter for consistency.

1. Click on **Add Input** → select **Time** → click the **pencil icon**.
2. Set **Label**: `Time Range`
3. Set **Token**: `time_range`
4. Again click **Add Input** → select **Submit**.
5. **Note:** For all panels created later, use this shared token `time_range`.

---

## 🧠 Task 1: Authentication Overview Panels

**Goal:** Give a quick summary of SSH activity and authentication statistics.

### 1️⃣ Total SSH Events

* **Panel Type:** Single Value
* **Time Picker:** Shared (`time_range`)
* **Title:** Total SSH Events
* **SPL Query:**

```spl
source="ssh_logs.json" host="LinuxServer" sourcetype="_json"
| stats count AS "Total SSH Events"
```

---

### 2️⃣ Successful Logins

* **Panel Type:** Single Value
* **Title:** Successful Logins
* **SPL Query:**

```spl
source="ssh_logs.json" host="LinuxServer" sourcetype="_json" event_type="Successful SSH Login"
| stats count AS "Successful Logins"
```

---

### 3️⃣ Failed Logins

* **Panel Type:** Single Value
* **Title:** Failed Logins
* **SPL Query:**

```spl
source="ssh_logs.json" host="LinuxServer" sourcetype="_json" event_type="Failed SSH Login"
| stats count AS "Failed Logins"
```

---

### 4️⃣ Connection Without Authentication

* **Panel Type:** Single Value
* **Title:** Invalid User Attempts
* **SPL Query:**

```spl
index=auth "sshd" "invalid user"
| stats count AS "Invalid User Attempts"
```

---

## 📈 Task 2: Login Activity Trends

**Goal:** Visualize login behavior and detect unusual spikes.

### 1️⃣ Failed Logins by Username

* **Panel Type:** Bar Chart
* **Title:** Failed Logins by Username
* **SPL Query:**

```spl
source="ssh_logs_new.json" host="LinuxNew" sourcetype="_json" event_type="Failed SSH Login"
| top username
```

---

### 2️⃣ Possible Brute Force (by IP)

* **Panel Type:** Statistics Table
* **Title:** Possible Brute Force by IP Address
* **SPL Query:**

```spl
source="ssh_logs_new.json" host="LinuxNew" sourcetype="_json" event_type="Multiple Failed Authentication Attempts"
| top id.orig_h
```

---

## 🌍 Task 3: Visualizing Brute-Force Attacks by Geo-Location

**Goal:** Display the origin of brute-force attempts on a world map.

### 1️⃣ Brute-Force Attack Geo Map

* **Panel Type:** Choropleth Map
* **Title:** Brute-Force Attacks by Geo-Location
* **SPL Query:**

```spl
source="ssh_logs_new.json" host="LinuxNew" sourcetype="_json" event_type="Multiple Failed Authentication Attempts"
| table id.orig_h
| iplocation id.orig_h
| stats count by Country
| geom geo_countries featureIdField="Country"
```

---

## ✅ Dashboard Outcome

By completing this dashboard:

* I visualized real-time SSH login trends.
* Identified failed and successful authentication patterns.
* Detected multiple failed attempts (potential brute-force).
* Mapped attacker IPs geographically for better threat visibility.

*(`./ss/dash.png`)*

---

## 🏁 Summary

This project improved my skills in:

* SPL query writing
* Dashboard creation
* Geo-based threat visualization
* Real-world SOC-style SSH log monitoring
