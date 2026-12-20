# Network Security Assessment

## 1. Objective
To perform a baseline network scan and identify an active local service using Nmap.

## 2. Tools Used
- Ubuntu WSL
- Nmap 7.98
- Python HTTP Server
- cURL

## 3. Baseline Scan
Target: 127.0.0.1

Command: nmap 127.0.0.1

Result:
- Host was up.
- 1000 default TCP ports were scanned.
- All 1000 scanned ports were closed.

## 4. Service Detection
A temporary Python HTTP server was started on localhost port 8000.

Command:
nmap -sV -p 8000 127.0.0.1

Result:
- Port: 8000/tcp
- State: Open
- Service: HTTP
- Detected software: SimpleHTTPServer 0.6
- Runtime: Python 3.14.4

## 5. HTTP Verification
Command:
curl -I http://127.0.0.1:8000

Result:
- HTTP/1.0 200 OK
- Server: SimpleHTTP/0.6 Python/3.14.4
- Content-Type: text/html

## 6. Conclusion
The assessment demonstrated how Nmap identifies open ports and detects services. The HTTP response confirmed that the local web server was functioning correctly.
