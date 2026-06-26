# Full Network Security Assessment Report

**Project:** Full Network Security Assessment

**Author:** Sk Md Afsaruddin

**Assessment Date:** 26 June 2026

**Tools Used:**

- Nmap 7.99
- Wireshark
- Nikto 2.6.0
- Visual Studio Code
- Git
- GitHub

---

# Executive Summary

A structured security assessment was conducted on a local network to identify active hosts, discover exposed services, analyse network traffic, and evaluate web server security.

The assessment identified two active hosts:

- TP-Link Router (192.168.0.1)
- macOS Host (192.168.0.176)

Network reconnaissance revealed multiple publicly accessible services including SSH, DNS, HTTP, HTTPS, MySQL, PostgreSQL and RTSP.

Traffic analysis using Wireshark showed DNS, ARP, TLS and normal network communication. During the capture period, no plaintext usernames or passwords were observed.

Nikto identified several web server configuration weaknesses including missing HTTP security headers and ETag information disclosure.

Overall, the network has a **Moderate Risk** posture. The highest priorities are restricting unnecessary services, strengthening web security headers, limiting database exposure, and disabling unused services.

---

# Scope of Assessment

## Target Network

192.168.0.0/24

## Primary Assets

- Router (192.168.0.1)
- Local macOS System (192.168.0.176)

## Assessment Window

26 June 2026

## Assessment Activities

- Host discovery
- Service enumeration
- Operating system detection
- Network traffic capture
- DNS analysis
- ARP analysis
- HTTP/TLS inspection
- Web vulnerability assessment

---

# Objectives

The objectives of this assessment were:

- Identify live hosts
- Detect open ports
- Identify running services
- Determine operating systems
- Capture network traffic
- Analyse network protocols
- Identify web server weaknesses
- Assess overall security posture
- Recommend remediation measures

---

# Assessment Methodology

The assessment followed a three-phase approach.

## Phase 1 – Reconnaissance

Nmap was used to identify live hosts, discover open TCP ports, detect running services and estimate operating systems.

## Phase 2 – Traffic Analysis

Wireshark was used to capture more than five minutes of network traffic. DNS, ARP, HTTP and TLS traffic were analysed to identify any sensitive information transmitted without encryption.

## Phase 3 – Web Vulnerability Assessment

Nikto was executed against the web interface running on the TP-Link router to identify common web server configuration weaknesses and missing security controls.

---

# Phase 1 – Network Reconnaissance (Nmap)

## Objective

The objective of this phase was to discover active hosts, identify open ports, detect running services, and estimate the operating systems of devices on the local network.

## Command Used

```bash
sudo nmap -sV -O 192.168.0.0/24 -oN scans/network_scan.txt
```

## Results Summary

The scan identified two active hosts on the local network.

| IP Address    | Device         | Status |
| ------------- | -------------- | ------ |
| 192.168.0.1   | TP-Link Router | Up     |
| 192.168.0.176 | macOS Host     | Up     |

---

## Host 1 – TP-Link Router (192.168.0.1)

| Port | State | Service | Version              |
| ---- | ----- | ------- | -------------------- |
| 22   | Open  | SSH     | Dropbear SSH 2011.54 |
| 53   | Open  | DNS     | ISC BIND 9.18.31     |
| 80   | Open  | HTTP    | BusyBox HTTP 1.19.4  |
| 443  | Open  | HTTPS   | BusyBox HTTP 1.19.4  |
| 1900 | Open  | UPnP    | MiniUPnP 1.8         |

### Operating System

Linux (Detected by Nmap)

### Screenshot

**Figure 1**

![Nmap Scan](evidence/screenshots/nmap_scan.png)

---

## Host 2 – macOS Device (192.168.0.176)

| Port | State | Service        |
| ---- | ----- | -------------- |
| 3306 | Open  | MySQL          |
| 5000 | Open  | RTSP / AirPlay |
| 5432 | Open  | PostgreSQL     |
| 7000 | Open  | RTSP           |

### Operating System

Apple macOS Monterey

---

## Observations

- Router management interface is accessible.
- SSH service is enabled.
- Database services are exposed on the macOS host.
- AirPlay/RTSP services are running.
- UPnP service is enabled on the router.

---

# Phase 2 – Traffic Analysis (Wireshark)

## Objective

Capture and analyse network traffic for common protocols and determine whether sensitive information is transmitted in plaintext.

## Capture Duration

More than 5 minutes

## Capture File

```
wireshark_capture.pcapng
```

---

## Protocol Analysis

### DNS

Observed DNS queries resolving domain names.

Filter used:

```
dns
```

Screenshot:

![DNS Analysis](evidence/screenshots/dns_filter.png)

---

### ARP

Observed Address Resolution Protocol traffic used for IP-to-MAC resolution.

Filter:

```
arp
```

Screenshot:

![ARP Analysis](evidence/screenshots/arp_filter.png)

---

### HTTP

Filter:

```
http
```

Observation:

No significant HTTP traffic was observed during the capture.

---

### TLS / HTTPS

Filter:

```
tls
```

Encrypted HTTPS traffic was observed.

---

## Sensitive Data Analysis

The packet capture was reviewed for:

- Usernames
- Passwords
- Cookies
- Authorization headers

### Result

No plaintext credentials or sensitive information were observed during the capture period.

---

# Phase 3 – Web Vulnerability Assessment (Nikto)

## Objective

Assess the web interface running on the TP-Link router for common web server misconfigurations and security weaknesses.

## Command Used

```bash
nikto -h http://192.168.0.1 -output scans/nikto_scan.txt
```

---

## Summary of Findings

Nikto successfully completed the assessment.

### Key Findings

- ETag information disclosure detected
- Missing Content-Security-Policy header
- Missing Strict-Transport-Security header
- Missing Referrer-Policy header
- Missing Permissions-Policy header
- Missing X-Content-Type-Options header
- Deprecated X-Frame-Options configuration

### Screenshot

![Nikto Scan](evidence/screenshots/nikto_scan.png)

---

## Risk Assessment

The web interface does not appear vulnerable to critical exploits; however, several recommended HTTP security headers are absent, reducing browser-side protections.

The router should be updated regularly, and recommended security headers should be enabled if supported by the firmware.

---

# Findings Register

The following table summarizes all security findings identified during the assessment.

| Finding ID | Description                                           | Severity      | Affected Asset    | Recommended Fix                                                   |
| ---------- | ----------------------------------------------------- | ------------- | ----------------- | ----------------------------------------------------------------- |
| F-001      | SSH service exposed on port 22                        | Medium        | TP-Link Router    | Restrict SSH access to trusted devices or disable if not required |
| F-002      | HTTP management interface available                   | Medium        | TP-Link Router    | Use HTTPS only and disable HTTP if supported                      |
| F-003      | UPnP service enabled                                  | Medium        | TP-Link Router    | Disable UPnP unless it is specifically required                   |
| F-004      | Missing Content-Security-Policy header                | Low           | Router Web Server | Configure CSP header                                              |
| F-005      | Missing Strict-Transport-Security header              | Low           | Router Web Server | Enable HSTS                                                       |
| F-006      | Missing Referrer-Policy header                        | Low           | Router Web Server | Configure Referrer-Policy                                         |
| F-007      | Missing Permissions-Policy header                     | Low           | Router Web Server | Configure Permissions-Policy                                      |
| F-008      | Missing X-Content-Type-Options header                 | Low           | Router Web Server | Add X-Content-Type-Options: nosniff                               |
| F-009      | ETag information disclosure                           | Low           | Router Web Server | Disable inode-based ETags                                         |
| F-010      | Database services exposed (3306 & 5432)               | High          | macOS Host        | Restrict database access using firewall rules                     |
| F-011      | AirPlay / RTSP services exposed                       | Low           | macOS Host        | Disable when not in use                                           |
| F-012      | No plaintext credentials observed in captured traffic | Informational | Local Network     | Continue using encrypted protocols                                |

---

# Risk Matrix

| Severity      | Number of Findings |
| ------------- | ------------------ |
| Critical      | 0                  |
| High          | 1                  |
| Medium        | 3                  |
| Low           | 7                  |
| Informational | 1                  |

---

# Remediation Roadmap

The following remediation plan is prioritized according to risk and implementation effort.

| Priority | Recommendation                               | Effort | Impact |
| -------- | -------------------------------------------- | ------ | ------ |
| 1        | Restrict MySQL and PostgreSQL access         | Easy   | High   |
| 2        | Disable unused services (RTSP/AirPlay)       | Easy   | High   |
| 3        | Disable UPnP if unnecessary                  | Easy   | Medium |
| 4        | Disable HTTP management or redirect to HTTPS | Medium | High   |
| 5        | Enable recommended HTTP security headers     | Medium | Medium |
| 6        | Update router firmware                       | Easy   | Medium |
| 7        | Regular vulnerability scanning               | Easy   | Medium |
| 8        | Periodic packet capture review               | Easy   | Low    |

---

# Security Recommendations

Based on the assessment, the following best practices are recommended:

- Keep router firmware updated.
- Disable unnecessary network services.
- Restrict database access using firewall rules.
- Enable HTTPS for all management interfaces.
- Disable UPnP unless required.
- Use strong passwords and multi-factor authentication where possible.
- Perform monthly vulnerability scans.
- Monitor network traffic for unusual activity.
- Maintain regular system updates and security patches.

---

# Conclusion

A structured security assessment of the local network was successfully completed using Nmap, Wireshark, and Nikto.

The assessment identified two active hosts, multiple exposed services, and several web server security configuration issues. No critical vulnerabilities or plaintext credentials were observed during packet analysis. However, exposed database services, enabled UPnP, and missing HTTP security headers represent opportunities to improve the network's security posture.

Overall, the environment demonstrates a moderate security posture. Implementing the recommended remediation steps will significantly reduce the attack surface and improve defense against common network threats.

---

# References

1. Nmap Official Documentation  
   https://nmap.org/book/

2. Wireshark User Guide  
   https://www.wireshark.org/docs/

3. Nikto Official Documentation  
   https://github.com/sullo/nikto

4. OWASP Top 10  
   https://owasp.org/www-project-top-ten/

5. Mozilla HTTP Security Headers  
   https://developer.mozilla.org/

6. MITRE CVE Database  
   https://cve.mitre.org/
