# Search-in-Splunk
Hello everyone. Today I would like to share some knowledge about Splunk, specifically related to search queries used for alerting and detection.

During my time working and practicing in a SOC environment, I have had the opportunity to analyze various types of logs from different security solutions, including Firewall, WAF, IDS/IPS, Windows Event Logs, Linux Audit Logs, and SIEM platforms such as QRadar and Splunk.

One of the most critical skills for a SOC Analyst is not only understanding logs, but also being able to design, optimize, and fine-tune search queries that can:
- Detect suspicious or malicious behavior
- Support threat hunting activities
- Reduce false positives
- Standardize alert logic
- Serve as a foundation for rule and use case development

This repository is a curated collection of alert search queries that I have gathered, used, and refined throughout my work and research. These queries focus on detecting common attack techniques and abnormal activities such as:
- Brute Force Attacks
- SQL Injection Attempts
- Web Shell / Reverse Shell Activity
- Suspicious Process Execution
- Privilege Escalation
- Lateral Movement
- Abnormal Network Connections
- Exploitation attempts (e.g., Log4j, RCE patterns)

Each search query will be presented with the following structure:
- Detection objective
- Detection logic explanation
- Breakdown of conditions used in the query
- Example of matching log events
- Tuning considerations to minimize false positives

The purpose of this collection is not just to share search syntax, but to explain the detection mindset behind each alert. In SOC operations, understanding why a query is written in a certain way is more important than simply copying it.

I hope this repository will be useful for students, SOC analysts, and anyone interested in improving their detection engineering and threat analysis skills.

1. 




Medium: https://medium.com/@mohitrdamke/splunk-basic-search-commands-beginners-guide-by-mohit-damke-012cff6c38b1
