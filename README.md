# Brute-Force-Detection-Splunk
Brute Force Login Detection & Alerting (Splunk)

📌 Overview

This project simulates a real-world Security Operations Center (SOC) detection use case using Splunk.

The system identifies brute-force login attacks by analyzing authentication logs and detecting repeated failed login attempts from the same IP address. When suspicious behavior is detected, a scheduled alert is automatically triggered, simulating real SOC monitoring workflows.

🚨 Detection Logic
Detect potential brute-force attacks by identifying:

🔴 IP addresses generating more than 3 failed login attempts

🔍 Detection Query (SPL)

index=* FAILED

| rex field=_raw "(?<ip>\d+\.\d+\.\d+\.\d+)"

| stats count by ip

| where count > 3


🔍 Explanation
index=* FAILED → Filters failed login events

rex → Extracts IP address using regex

stats count by ip → Counts attempts per IP

where count > 3 → Flags suspicious activity


🚨 Alert Configuration
Setting	Value

Alert Name	Brute Force Login Detection

Alert Type	Scheduled

Schedule	Every 1 minute (* * * * *)

Trigger Condition	Number of results > 0

Trigger Mode	Once

Action	Add to Triggered Alerts

Severity	Medium

📸 Alert Triggered (Proof)
🔔 Triggered Alert


<img width="1278" height="948" alt="image" src="https://github.com/user-attachments/assets/5a9f4517-9cc1-4ca3-b35e-62cdd2134398" />


🧠 Detection Evidence


<img width="1276" height="832" alt="image" src="https://github.com/user-attachments/assets/862ab8e6-a2a8-44e3-9bbb-47ff9b5dc796" />
 

🧾 Sample Log Format

2026-04-23 10:01:00, 192.168.1.10, admin, FAILED

2026-04-23 10:01:05, 192.168.1.10, admin, FAILED

2026-04-23 10:01:10, 192.168.1.10, admin, FAILED


🔐 SOC Use Case

This project simulates how SOC analysts:

Monitor authentication logs in a SIEM
Detect brute-force login attempts
Identify malicious IP addresses
Trigger alerts for suspicious activity
Investigate abnormal login patterns

🧠 What I Learned
Writing detection rules using SPL
Extracting fields using regex (rex)
Configuring alerts in Splunk
Understanding detection thresholds
Simulating real SOC alert workflows
Analyzing login attack patterns

💡 Key Insight

Even simple log data can reveal clear attack patterns when analyzed properly.
A single IP with repeated failed logins is often an indicator of a brute-force attack.

🔮 Future Improvements

🚨 Integrate email/Slack alert notifications

📊 Add severity-based alerting

🔍 Correlate IP activity with user behavior

⚡ Implement real-time alert tuning

🧠 Add anomaly-based detection (AI/ML)



▶️ How to Reproduce


Install Splunk Enterprise (local instance)

Ingest sample authentication logs

Run the detection query (above)

Create a scheduled alert:

Cron: * * * * *

Trigger: results > 0

Simulate failed logins


Verify alert in:

Activity → Triggered Alerts

👨‍💻 Author

Dipan Khatri
Cybersecurity Enthusiast | Aspiring SOC Analyst

🔗 GitHub: https://github.com/Dipan-Khatri

🔗 LinkedIn: https://www.linkedin.com/in/dipan-khatri/
