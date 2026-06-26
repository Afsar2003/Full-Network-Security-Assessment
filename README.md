# Full Network Security Assessment Project

## Overview

This project demonstrates a complete network security assessment of a local test network using industry-standard security tools.

The assessment includes:

- Network Reconnaissance using Nmap
- Network Traffic Analysis using Wireshark
- Web Vulnerability Assessment using Nikto
- Risk Assessment
- Remediation Roadmap
- Professional Security Report

---

## Objectives

- Discover active hosts on the network
- Identify open ports and running services
- Capture and analyze network traffic
- Detect potential web server vulnerabilities
- Document findings professionally
- Recommend remediation strategies

---

## Tools Used

- Nmap
- Wireshark
- Nikto
- Visual Studio Code
- Git
- GitHub

---

## Project Structure

```
Full Network Security Project/
│
├── evidence/
│   └── screenshots/
│
├── scans/
│   ├── host_scan.txt
│   ├── network_scan.txt
│   ├── nikto_scan.txt
│   └── nmap_services.xml
│
├── wireshark_capture.pcapng
├── network_security_assessment.md
├── README.md
└── .gitignore
```

---

## Assessment Phases

### Phase 1 – Reconnaissance

Performed host discovery and service enumeration using Nmap.

### Phase 2 – Traffic Analysis

Captured and analyzed DNS, ARP, HTTP, and TLS traffic using Wireshark.

### Phase 3 – Web Vulnerability Scan

Performed vulnerability assessment using Nikto.

---

## Findings

- Open SSH service
- Open HTTP/HTTPS management interface
- MySQL service detected
- PostgreSQL service detected
- RTSP/AirPlay services detected
- Missing HTTP Security Headers
- ETag Information Leakage

---

## Recommendations

- Restrict database access
- Disable unused services
- Configure HTTP security headers
- Enforce HTTPS
- Disable UPnP if unnecessary
- Regular firmware updates

---

## Author

Sk Md Afsaruddin
+91 9830442752
skmdafsaruddin2@gmail.com
