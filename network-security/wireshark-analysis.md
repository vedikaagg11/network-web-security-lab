# Network Traffic Analysis

## Objective
To capture and analyze local HTTP network traffic using TShark.

## Tool Used
TShark 4.6.4 (Wireshark command-line packet analyzer).

## Capture Configuration
- Interface: Loopback (lo)
- Capture filter: tcp port 8000
- Target: 127.0.0.1
- Capture file: captures/http-traffic.pcap
- Total captured packets: 11

## Traffic Generation
HTTP HEAD requests were generated using cURL:
curl -I http://127.0.0.1:8000

## Analysis Results
- Source IP: 127.0.0.1
- Destination IP: 127.0.0.1
- HTTP method observed: HEAD
- HTTP response code observed: 200

## Conclusion
The packet capture demonstrated local TCP communication and successful HTTP request-response activity. TShark was used to extract and inspect HTTP protocol fields from the captured traffic.




---

## OWASP Juice Shop Traffic Analysis

### Objective
To capture and inspect network traffic generated while interacting with the locally hosted OWASP Juice Shop application.

### Tools Used
- Wireshark 4.6.9
- Adapter for loopback traffic capture

### Capture Configuration
- Target application: OWASP Juice Shop
- Target URL: http://localhost:3000
- Display filter: `tcp.port == 3000`
- Capture file: `wireshark-juiceshop.pcapng`

### Observations
- Captured TCP traffic between the browser and the local application.
- Observed TCP acknowledgements and connection termination packets.
- Identified WebSocket traffic associated with port 3000.
- Successfully filtered packets using the TCP port display filter.

### Conclusion
Wireshark successfully captured and filtered local network traffic generated while accessing OWASP Juice Shop. This exercise provided practical experience in inspecting TCP communication and application-related traffic.