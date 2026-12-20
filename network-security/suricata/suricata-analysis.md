# Suricata Intrusion Detection Analysis

## 1. Objective
To configure custom Suricata IDS rules and test their detection capability against captured local network traffic.

## 2. Tool Used
- Suricata 8.0.3
- Ubuntu WSL

## 3. Experiment A: HTTP Traffic Detection

- Input capture: http-traffic.pcap
- Interface originally captured: Loopback (lo)
- Protocol: HTTP over TCP
- Traffic tested: HTTP HEAD request
- Custom rule: Detect HTTP HEAD requests
- Result: Suricata successfully generated a custom alert.
- Signature ID: 1000001
- Priority: 3

## 4. Experiment B: Juice Shop Traffic Detection

- Input capture: wireshark-juiceshop.pcapng
- Analysis mode: Offline packet analysis
- Detection target: TCP traffic directed to port 3000
- Custom rule: Detect TCP traffic to port 3000
- Packets processed: 5,872
- Custom rule matches: 348
- Alert output: fast.log

## 5. Results

Suricata successfully processed the saved packet capture and generated 348 alerts matching the custom detection rule.

The alerts demonstrate that Suricata can identify traffic matching configured detection signatures.

These alerts indicate matching traffic, not confirmed malicious activity.

## 6. Conclusion

The experiments demonstrated custom IDS rule creation, configuration validation, offline packet analysis and alert generation using Suricata.

The results show how network traffic can be inspected and monitored using signature-based intrusion detection.
