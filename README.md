# Integrated SOC Automation & Response Pipeline

# Project Objective
The objective of this project was to architect and deploy a production-modeled Security Operations Center environment. By integrating Wazuh (SIEM/EDR), Shuffle (SOAR), and TheHive (Case Management), I established a centralized log management and automated incident response pipeline.

The goal was to move beyond simple log collection to automated threat enrichment, reducing the "Time to Respond" by automating the triage of high-fidelity indicators of compromise (IOCs) such as malicious file hashes and command-line arguments.

# Tools 
- Wazuh: Open-source SIEM and XDR used for log collection, correlation, and endpoint monitoring.
- TheHive: Scalable 3-in-1 open-source Security Incident Response Platform.
- Shuffle: SOAR platform used to create automated workflows and API integrations.
- Sysmon: Enhanced Windows logging to provide deep visibility into process creation and network connections.
- Vultr: Cloud infrastructure provider used to host the Wazuh and TheHive servers.
- VirusTotal API: Used for automated IP and file hash reputation checks.

# Skills Gained
- Security Architecture: Designed a multi-tier security stack spanning cloud (Vultr) and local (Windows VM) environments
- Log Analysis & Decoders: Configured Wazuh decoders and custom rules to identify advanced adversary techniques. Successfully detected Credential Dumping attempts by simulating an attack with Mimikatz, capturing the specific Sysmon Event IDs associated with unauthorized memory access.
- SOAR Automation: Developed logic-based workflows in Shuffle to automate the initial triage and enrichment process, drastically reducing the manual workload required to investigate high-volume alerts.
- API Integration: Successfully integrated third-party threat intelligence into the security pipeline via REST APIs.
- Incident Case Management: Utilized TheHive to document the lifecycle of an alert, from initial detection to final remediation and closure.

# Technical Challenges Overcome
- Data Normalization: Developed Regular Expressions to extract isolated SHA256 hashes from concatenated Wazuh alert strings, ensuring API compatibility.
- Protocol Negotiation: Debugged REST API communication issues between Shuffle and TheHive by manually configuring HTTP Headers (Content-Type: application/json) to resolve schema mismatches.

# Outcomes 
### 1. Endpoint Monitoring and SIEM Integration
- Successfully deployed the Wazuh manager in the cloud and registered a Windows 10 endpoint.
<img width="1717" height="515" alt="image" src="https://github.com/user-attachments/assets/61ae962c-8d05-4669-bf9a-d23de1719f29" />

### 2. Detection of Credential Access
- Simulated a post-exploitation scenario by executing Mimikatz to test the environment's detection fidelity.
- Wazuh successfully triggered a high-severity alert.
- Captured critical forensic artifcats, including parent process, SHA256 file hash, and ProcessID, allowing for reconstruction of the execution chain
<img width="1599" height="272" alt="image" src="https://github.com/user-attachments/assets/f8afe169-7c54-4f94-9838-a5dda0637edc" />

### 3. Automated Threat Enrichment and Incident Triage  
- Integrated Shuffle to automate the manual steps of an investigation.
- Upon detection of an IOC, the pipeline triggers an automated workflow that queries the VirusTotal API for file/IP reputation.
<img width="1119" height="332" alt="image" src="https://github.com/user-attachments/assets/ed24fe99-a7dc-4215-ac3e-e42ac819be28" />

- The system automatically enriches the alert and generates a comprehensive incident ticket in TheHive, reducing the Mean Time to Respond by eliminating manual lookups.
<img width="1204" height="707" alt="image" src="https://github.com/user-attachments/assets/467fbc6e-0b5e-4946-9059-30013112f0bd" />
