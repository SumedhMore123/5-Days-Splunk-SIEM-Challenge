# Splunk Installation Steps (Parrot OS 6.12.32-amd64)

## Objective

Set up **Splunk Enterprise** on Parrot OS to build a foundation for log collection and security event analysis.

---

## Step 1: Download Splunk Package

```bash
wget -O splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb \
"https://download.splunk.com/products/splunk/releases/9.3.0/linux/splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb"
```

---

## Step 2: Install Splunk

```bash
sudo dpkg -i splunk-9.3.0-51ccf43db5bd-linux-2.6-amd64.deb
```

---

## Step 3: Enable and Start Splunk

```bash
cd /opt/splunk/etc
nano splunk-launch.conf
##include: 
SPLUNK_BINDIP=0.0.0.0
##navigate to:
cd /opt/splunk/bin
sudo ufw allow 8000/tcp
sudo ./splunk enable boot-start --accept-license
sudo ./splunk start
```

When prompted, set up the **admin username** and **password**.

---

## Step 4: Access the Web Interface

Open your browser and navigate to:

```
http://<your-ip>:8000
```

Log in using the credentials you created.

---

## Verification

Check Splunk status:

```bash
sudo systemctl status Splunkd
```

---

## Result

✅ Splunk successfully installed on Parrot OS
✅ Configured to auto-start at boot
✅ Ready for log ingestion and SOC analysis
