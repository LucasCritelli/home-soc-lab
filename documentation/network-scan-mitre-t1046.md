# Network Service Discovery — MITRE ATT&CK T1046

## Objective
Identify exposed network services on a Windows 10 endpoint using Nmap.

## Detection & Analysis

### 1. Initial Scan — All Ports Filtered

An initial `nmap -sS -sV -O 192.168.100.30` scan returned all 1000 scanned ports as filtered (no response), indicating the Windows Firewall was blocking inbound probes by default.

![Initial scan: all ports filtered](screenshots/documentationprints/nmap-all-ports-filtered.png)

### 2. Opening a Test Port

To observe the detection pipeline end-to-end, an inbound firewall rule was created on the Windows endpoint to allow TCP/8080 (`New-NetFirewallRule -DisplayName "SOC-LAB TCP 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow`), intentionally exposing one service for the test.

![Firewall rule opening TCP/8080](screenshots/documentationprints/firewall-rule-port-8080.png)

### 3. Port Found Open

A follow-up scan identified TCP/8080 as open, running Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP), with Nmap's OS fingerprinting guessing a Windows 10/11/Server 2019 host.

![TCP/8080 identified as open](screenshots/documentationprints/nmap-port-8080-open.png)

## Recommendations / Mitigations

- Keep the Windows Firewall in default-deny for inbound connections; only open ports required by a running service.
- Monitor for repeated connection attempts across sequential ports/hosts, which indicate scanning activity (Sysmon Event ID 3 combined with Wazuh correlation rules).
- Disable or restrict SSDP/UPnP-related services if not required, since they can expose additional attack surface (as seen with the Microsoft HTTPAPI httpd service on 8080).
