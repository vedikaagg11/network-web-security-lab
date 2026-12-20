# Network & Web Security Lab

A hands-on cybersecurity project covering network scanning, packet analysis, intrusion detection, and web application security testing.

## Project Overview

This project demonstrates practical security assessment techniques using industry-standard tools in a controlled local lab environment.

## Objectives

- Identify open ports and running services.
- Capture and analyse network traffic.
- Configure custom IDS detection rules.
- Perform web application security testing.
- Document security observations and recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Ubuntu WSL | Lab environment |
| Nmap 7.98 | Network scanning |
| Wireshark / TShark | Packet analysis |
| Suricata 8.0.3 | Intrusion detection |
| OWASP Juice Shop | Vulnerable web application |
| OWASP ZAP 2.17.1 | Web security assessment |
| cURL | HTTP request testing |

## Practical Experiments

### 1. Network Scanning – Nmap

- Performed baseline scanning of localhost.
- Identified accessible services and open ports.
- Detected OWASP Juice Shop on TCP port 3000.
- Identified a temporary HTTP server on port 8000.

### 2. Network Traffic Analysis – Wireshark

- Captured local HTTP traffic.
- Inspected TCP communication and HTTP requests.
- Analysed traffic generated while accessing Juice Shop.
- Used filters to inspect relevant packets.

### 3. Intrusion Detection – Suricata

- Created and validated custom IDS rules.
- Analysed saved packet captures in offline mode.
- Processed 5,872 packets and recorded 348 rule matches for traffic directed to port 3000.
- Generated and reviewed IDS alerts.

Note: Rule matches indicate traffic matching a configured signature and do not independently confirm malicious activity.

### 4. Web Application Security Testing – OWASP ZAP

- Performed an automated scan against the locally hosted Juice Shop.
- Documented Content Security Policy (CSP) and CORS configuration alerts.
- Reviewed authentication and HTTP response headers.
- Recorded scanner observations for further manual validation.

Scanner findings are not automatically confirmed exploitable vulnerabilities.

## Key Security Observations

- Nmap identified accessible local services.
- Wireshark provided visibility into application traffic.
- Suricata generated signature-based IDS alerts.
- ZAP highlighted HTTP security-header and CORS configuration issues for review.
- Unauthenticated API requests returned HTTP 401.
- Authenticated identity checks returned the logged-in test account.

## Repository Structure

```text
network-web-security-lab/
├── README.md
├── network-security/
│   ├── captures/
│   ├── findings.md
│   ├── nmap-analysis.md
│   ├── wireshark-analysis.md
│   └── suricata/
└── web-application-security/
    ├── evidence/
    ├── zap-scan-report.md
    └── zap-session/
