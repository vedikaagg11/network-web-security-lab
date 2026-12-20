## Tools Used
# Network & Web Security Lab

A hands-on cybersecurity project involving network scanning, packet analysis, intrusion detection and web application security testing.

## Tools Used
- Ubuntu WSL
- Nmap 7.98
- Wireshark / TShark
- Suricata 8.0.3
- OWASP Juice Shop
- OWASP ZAP 2.17.1
- cURL

## Experiments

### 1. Nmap
- Performed baseline network scanning on localhost.
- Identified open TCP ports and services.
- Detected the Juice Shop service on port 3000.

### 2. Wireshark
- Captured local HTTP traffic.
- Inspected TCP communication, HTTP requests and responses.
- Analysed traffic generated while accessing Juice Shop.

### 3. Suricata
- Created and validated custom IDS detection rules.
- Analysed saved packet captures in offline mode.
- Processed 5,872 packets and recorded 348 matches for traffic directed to port 3000.
- Generated and reviewed IDS alerts.

Note: Rule matches do not independently confirm malicious activity.

### 4. OWASP ZAP
- Performed an automated scan of the locally hosted OWASP Juice Shop.
- Documented CSP header and CORS configuration alerts.
- Reviewed informational observations.
- Recorded authentication and response-header checks.

Scanner findings require manual validation before being considered confirmed vulnerabilities.

## Key Learning
- Network reconnaissance and service identification.
- Packet capture and traffic inspection.
- Signature-based intrusion detection.
- Web application security assessment.
- Security findings documentation.

## Disclaimer
All testing was conducted in a local educational lab using the intentionally vulnerable OWASP Juice Shop application. No unauthorised systems were tested.

## Author
Vedika Aggarwal
