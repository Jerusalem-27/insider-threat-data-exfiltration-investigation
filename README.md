# Insider Threat Detection & Data Exfiltration Investigation

---

## Overview  
Conducted a comprehensive incident response investigation on a compromised Windows system to identify unauthorized access, analyze malicious activity, and confirm data exfiltration. The investigation revealed insider-assisted access, deployment of spyware (keylogger), and confirmed data exfiltration through FTP and email communication.
By correlating network traffic, host artifacts, and email evidence, the full attack chain was reconstructed from initial access to data transfer.

---

## Investigation Evidence  

### 1. Suspicious Network Activity Detection  

<p align="center">
  <img src="./evidence/01 - suspicious-file-transfer.png" width="800">
</p>

Identified abnormal outbound traffic involving FTP communication with an external IP, indicating potential unauthorized data transfer.

---

### 2. FTP Session Reconstruction  

<p align="center">
  <img src="./evidence/02 - ftp-login-activity.png" width="800">
</p>

Reconstructed FTP sessions to extract authentication data and file transfer activity, confirming successful login using valid employee credentials.

---

### 3. Email Communication Analysis  

<p align="center">
  <img src="./evidence/03 - email-communication.png" width="800">
</p>

Analyzed email artifacts and identified communication between an internal user and an external entity, confirming insider involvement.

---

### 4. Spyware Deployment Evidence  

<p align="center">
  <img src="./evidence/04 - keylogger-instruction.png" width="800">
</p>

Discovered email instructions directing installation of keylogger spyware, indicating intentional monitoring and credential harvesting.

---

### 5. Registry & Persistence Analysis  

<p align="center">
  <img src="./evidence/05 - registry-firewall-rule.png" width="800">
</p>

Analyzed Windows Registry and identified firewall rule modifications allowing unauthorized software communication, confirming persistence and evasion.

---

### 6. Data Exfiltration Confirmation  

<p align="center">
  <img src="./evidence/06 - email-data-exfiltration.png" width="800">
</p>

Verified sensitive data transfer through email attachments and FTP sessions, confirming successful data exfiltration.

---

## Detection Logic Summary  

The detection logic focuses on identifying insider-assisted compromise and data exfiltration through multi-source correlation.

- Monitored FTP traffic to detect unauthorized authentication and file transfer activity  
- Reconstructed network sessions to extract credentials and validate external communication  
- Analyzed email artifacts to identify insider coordination and malicious intent  
- Detected spyware installation through email-based delivery mechanisms  
- Identified persistence through registry modifications and firewall rule changes  
- Correlated network, host, and email evidence to reconstruct the full attack timeline  
- Confirmed data exfiltration through multiple channels (FTP and email)  

This approach enables detection of complex insider threats that combine legitimate access with malicious activity.

---

## Attack Scenario  
An attacker collaborates with an insider to gain access to internal systems and exfiltrate sensitive data.
To achieve this, the attacker:

- Uses valid employee credentials for system access  
- Communicates via email to coordinate actions  
- Deploys a keylogger to capture sensitive information  
- Modifies system configurations to maintain persistence  
- Transfers data externally using FTP and email channels  

This attack leverages trusted access to bypass traditional security controls.

---

## Detection Focus  
- Unauthorized FTP authentication and file transfer  
- Use of valid credentials for malicious activity  
- Insider communication through email  
- Spyware (keylogger) installation and execution  
- Registry-based persistence mechanisms  
- Firewall rule modifications enabling malware communication  
- Data exfiltration via FTP and email attachments  

---

## Data Sources  
- Packet Capture (PCAP Data)  
- Email Artifacts (Outlook OST Files)  
- Windows Registry  
- Disk Image (NTFS File System)  

---

## Investigation Approach  

1. Traffic Analysis  
   Identified suspicious outbound FTP communication from packet capture data  

2. Session Reconstruction  
   Extracted FTP credentials and validated file transfer activity  

3. Email Analysis  
   Investigated internal and external communication to confirm insider involvement  

4. Malware Identification  
   Detected keylogger installation through email instructions  

5. Persistence Analysis  
   Examined registry entries and firewall rules for unauthorized modifications  

6. Data Exfiltration Verification  
   Confirmed sensitive data transfer via FTP and email attachments  

7. Evidence Correlation  
   Combined network, host, and email data to reconstruct the full attack timeline  

---

## Key Findings  
- High: Unauthorized FTP access using valid internal credentials  
- High: Insider involvement confirmed through email communication  
- High: Spyware (keylogger) installed for credential monitoring  
- High: Data exfiltration via FTP and email channels  
- High: Registry and firewall modifications enabling persistence  

---

## Security Improvements  
- Enforce strict credential monitoring and access control policies  
- Disable or restrict insecure protocols such as FTP  
- Implement Endpoint Detection & Response (EDR) solutions  
- Monitor email communications for data leakage and insider threats  
- Audit registry and firewall changes for unauthorized modifications  
- Apply behavioral analytics to detect insider threat activity  

---

## Technologies & Tools  
- NetWitness Investigator (Network Traffic Analysis)  
- Paraben E3 (Disk, Registry, Email Forensics)  
- PCAP Analysis Tools  
- Windows Forensic Artifacts  

---

## Skills Demonstrated  
- Incident Response & Digital Forensics  
- Network Traffic Analysis (PCAP)  
- Email Forensics & Insider Threat Detection  
- Registry & Persistence Analysis  
- Data Exfiltration Detection  
- Multi-Source Evidence Correlation  

---

## Why This Project Matters  
Insider threats represent one of the most difficult security challenges, as they involve trusted users performing malicious actions. This project demonstrates how combining network, host, and email forensics enables detection of complex attacks that bypass traditional defenses and highlights the importance of visibility across multiple data sources.

---

## Conclusion  
This investigation demonstrated how insider collaboration, credential misuse, and lack of monitoring can lead to successful data exfiltration. By correlating network traffic, email communication, and host-based artifacts, the full attack lifecycle was reconstructed, providing clear visibility into attacker behavior and system compromise.
The findings emphasize the importance of layered security controls, continuous monitoring, and proactive detection strategies to mitigate insider threats.

---

## Disclaimer  
This project was conducted in a controlled environment using simulated data for defensive security and forensic investigation purposes.
