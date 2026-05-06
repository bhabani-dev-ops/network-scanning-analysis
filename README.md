# 🔍 Network Scanning & Analysis

> **Cybersecurity Project Report** | Beginner Red Team | TryHackMe Lab | May 2026

---

## 📋 Project Overview

This project demonstrates network scanning and traffic analysis skills using industry-standard tools in a **controlled, legal lab environment** on TryHackMe. The goal was to perform host discovery, port scanning, service enumeration, and network traffic analysis — core skills used in real-world penetration testing.

| Detail | Information |
|--------|-------------|
| **Platform** | TryHackMe (AttackBox) |
| **Tools Used** | Nmap, Wireshark |
| **Difficulty** | Beginner |
| **Date Completed** | May 2026 |

---

## 🛠️ Tools Used

### Nmap (Network Mapper)
Nmap is a free, open-source tool used for network discovery and security auditing. It is widely used by penetration testers and security professionals to identify live hosts, open ports, running services, and operating systems on a network.

### Wireshark
Wireshark is a network protocol analyzer that captures and inspects network traffic in real time. It allows analysts to examine packets at a granular level, identify protocols, and detect anomalies in network communication.

---

## 🔄 Methodology

1. Set up the lab environment using TryHackMe AttackBox
2. Performed host discovery to confirm the target machine was online
3. Conducted port scanning to identify open ports and running services
4. Ran aggressive scans to detect OS information and service versions
5. Analyzed network traffic using Wireshark to identify protocols and connections
6. Saved scan results to output file for documentation

---

## 📡 Nmap Scanning

### 4.1 Host Discovery
```bash
nmap -sn 10.48.157.174
```
A ping scan was performed to confirm the target host was alive and reachable on the network.

### 4.2 SYN Scan (Stealth Scan)
```bash
nmap -sS 10.48.157.174
```
A TCP SYN scan was performed — fast and relatively stealthy as it never completes the full TCP handshake.

### 4.3 Service Version Detection
```bash
nmap -sV 10.48.157.174
```
Used to identify what software and version is running on each open port — critical for identifying potential vulnerabilities.

### 4.4 Aggressive Scan
```bash
nmap -A 10.48.157.174
```
Combines OS detection, version detection, script scanning, and traceroute for comprehensive target information.

### 4.5 Saving Scan Output
```bash
nmap -oN output.txt 10.48.157.174
```
Scan results saved to a text file for documentation and future reference.

---

## 🔑 Key Findings

Open ports and services discovered on the target machine:

| Port | Protocol | Service | Version |
|------|----------|---------|---------|
| 7 | TCP | Echo | N/A |
| 9 | TCP | TCPWrapped | N/A |
| 13 | TCP | Daytime | N/A |

---

## 📊 Wireshark Traffic Analysis

Wireshark was used to capture and analyze network traffic from a provided pcap file (`http1.pcapng`).

### Packet Overview
- **Total packets captured:** 43
- **Protocols identified:** TCP, HTTP, DNS

### Filters Applied

| Filter | Purpose |
|--------|---------|
| `http` | Isolated HTTP request and response packets |
| `dns` | Identified DNS query and response packets |
| Follow TCP Stream | Reconstructed full conversation between two hosts |

---

## 🧠 Learning Outcomes

- ✅ Performed host discovery using Nmap ping scan
- ✅ Conducted SYN and aggressive port scans
- ✅ Identified open ports, services, and software versions
- ✅ Saved and documented scan results professionally
- ✅ Analyzed real network traffic using Wireshark
- ✅ Applied display filters to isolate HTTP, DNS, and TCP protocols
- ✅ Reconstructed TCP conversations using Follow Stream feature

---

## 💻 Environment

| Component | Details |
|-----------|---------|
| **Platform** | TryHackMe (tryhackme.com) |
| **Attack Machine** | THM AttackBox (Linux) |
| **Scanning Tool** | Nmap 7.80 |
| **Analysis Tool** | Wireshark |
| **Target Environment** | Controlled lab — legal and ethical ✅ |

---

## 📝 Conclusion

This project successfully demonstrated the fundamentals of network scanning and traffic analysis. Using Nmap, open ports and services were enumerated on a target machine, simulating the reconnaissance phase of a penetration test. Wireshark analysis provided hands-on experience with packet-level inspection and protocol analysis.

These skills form the foundation of ethical hacking and are directly applicable in real-world security assessments, SOC analyst roles, and penetration testing engagements.

---

## 📌 Resume Line

**Network Scanning & Analysis | Nmap, Wireshark, TryHackMe | May 2026**
- Performed host discovery and port scanning on a virtual lab using Nmap in a controlled environment
- Identified open ports, services, and OS details using SYN, version, and aggressive scan techniques
- Analyzed network traffic using Wireshark — applied HTTP, DNS, and TCP stream filters on live pcap data
- Documented findings in a professional penetration testing report format

---

> ⚠️ *All activities were performed in a legal, controlled lab environment on TryHackMe. No unauthorized systems were accessed.*
