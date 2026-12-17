<div align="center">

<img src="./header.svg" width="700" alt="Yuri Martins: SOC & Blue Team">

### SOC Analyst (Junior) · Blue & Purple Team · Detection Engineering · Python

Cybersecurity student at **FIAP** · **Top 6%** on TryHackMe · Based in Brazil, open to remote work and relocation to Europe

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yuri%20Martins-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yuri-martins-soc/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Top%206%25-C11111?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/piormorte)

</div>

---

## 👋 About me

I'm a cybersecurity student focused on **Security Operations (SOC), Blue Team and Purple Team** work, with a background in software development.

I learn by building: I study an attack in a lab, then write the detection for it, document the investigation and turn the lesson into a project. Knowing how software is built helps me understand how it fails, how it gets abused and how to spot that in the logs.

## 🛡️ Featured projects

### [Splunk Detection Lab](https://github.com/piormorte/splunk-detection-lab) · SIEM home lab

A home SOC lab: Windows telemetry goes through a **Splunk Universal Forwarder** into **Splunk**, safe attack simulations generate activity, and SPL detections catch it.

- 5 detections mapped to **MITRE ATT&CK** (T1059.001, discovery T1033/T1082/T1016, T1053.005, T1547.001, T1136.001), each with triage steps and false positives
- every rule works with **Sysmon or native Windows Security events** (4688, 4698, 4657, 4720), tested end to end on Windows 11
- custom XML field extraction, dashboard and Docker Compose deployment; real issues hit and fixed are documented

`Splunk` `SPL` `SIEM` `Windows Event Logs` `Sysmon` `MITRE ATT&CK` `Docker`

### [Detection as Code](https://github.com/piormorte/detection-as-code) · Sigma rules with CI

Windows detection rules managed like software: every push lints, tests and converts them automatically.

- 12 **Sigma** rules across execution, persistence, credential access, stealth and impact, mapped to **MITRE ATT&CK v20**
- each rule is unit-tested against attack events that must match and benign events that must not (150+ tests)
- GitHub Actions converts the rules to **Splunk SPL** and to **KQL for Microsoft Sentinel and Defender XDR**, and publishes an **ATT&CK Navigator** coverage layer

`Sigma` `Detection Engineering` `pySigma` `Splunk` `KQL` `Microsoft Sentinel` `GitHub Actions` `Python` `MITRE ATT&CK`

### [Phishing Triage](https://github.com/piormorte/phishing-triage) · email analysis CLI

Does the first ten minutes of a reported-phishing ticket: reads the `.eml`, scores what it finds and writes a ticket-ready report.

- checks **SPF/DKIM/DMARC**, Reply-To and display-name spoofing, look-alike and mismatched links, risky attachments
- findings mapped to **MITRE ATT&CK**, defanged IOCs, Markdown or JSON output, optional **VirusTotal / AbuseIPDB** lookups
- never visits links or opens attachments; no dependencies; 55 offline tests in CI

`Email Security` `Phishing Analysis` `Python` `Incident Response` `MITRE ATT&CK`

### [IOC Enricher](https://github.com/piormorte/ioc-enricher) · threat intel CLI

Paste an alert or a threat report; get every indicator in it checked against five threat-intel sources, one verdict each.

- extracts and refangs URLs, domains, IPs, hashes, emails and CVEs, filtering the usual false positives (paths, file names, code)
- enriches with **VirusTotal, AbuseIPDB, GreyNoise, Shodan InternetDB and ThreatFox**, with rate limiting and a local cache
- outputs a ticket-ready Markdown table, JSON or a **Splunk lookup**; no dependencies; 83 offline tests in CI

`Threat Intelligence` `IOC Enrichment` `Python` `Splunk` `VirusTotal`

### [É golpe?](https://github.com/piormorte/e-golpe) · public scam checker · [live site](https://piormorte.github.io/e-golpe/)

A free page for anyone in Brazil who gets a suspicious message: paste the text, link or boleto and get the scam signs explained in plain Portuguese, with what to do next.

- flags look-alike domains of banks and government services, shortened and disguised links, requests for codes or "release fees", and well-known scam scripts
- validates **boleto** check digits and shows the receiving bank, amount and due date
- **private by construction**: runs fully in the browser, a CSP with `connect-src 'none'` blocks every connection; never says "safe"; 63 tests in CI, including genuine bank messages that must not raise alarms

`Phishing Analysis` `Security Awareness` `JavaScript` `CSP` `Privacy by design`

### [Wazuh AD Detections](https://github.com/piormorte/wazuh-ad-detections) · Active Directory attack rules

Wazuh rules for common **Active Directory attacks** in a domain controller's Security log, each one tested on a real Wazuh manager in CI.

- 8 rules mapped to **MITRE ATT&CK**: Kerberoasting, AS-REP roasting, DCSync, SPN on user accounts, password spraying (NTLM and Kerberos), pass-the-hash logons
- 27 cases replayed through `wazuh-logtest`, with benign look-alikes that must not fire; a mutation check proves every rule condition is tested

`Wazuh` `Active Directory` `Detection Engineering` `Windows Event Logs` `MITRE ATT&CK`

### [Mini SOC Lab](https://github.com/piormorte/mini-soc-lab) · detection engineering

A SOC pipeline in Python: synthetic authentication telemetry → normalization → correlation rules → SOC web console.

- 3 detection rules mapped to **MITRE ATT&CK** (T1110 Brute Force, T1078 Valid Accounts)
- real-time Flask dashboard with alerts, severity and top sources
- investigation playbook, unit tests and CI with GitHub Actions

`Python` `Flask` `Detection Engineering` `Log Analysis` `MITRE ATT&CK`

### [Liner](https://github.com/piormorte/spotifywrapper) · privacy-first web app

A local-first PWA that analyzes a user's full music listening history from their own data export. **All processing happens in the browser: no data leaves the device.**

- written in TypeScript with a strict module structure
- unit tests (Vitest), end-to-end tests (Playwright, desktop and mobile) and a load test with 520k records
- CI pipeline (format, lint, typecheck, tests, build) and documented security headers and privacy model

`TypeScript` `PWA` `Testing` `CI/CD` `Privacy by design`

### [Cybersecurity Knowledge Base](https://github.com/piormorte/studies) · hands-on study notes

Structured notes from my lab work: **76+ documented TryHackMe rooms** and 15 areas, including Splunk, Wireshark, Blue Team, Windows Security / Active Directory, Networking, Linux, Web Security and OSINT. Each topic connects **attack → impact → detection → mitigation**.

## 🧰 Skills

| Area | Tools and topics |
|---|---|
| **SOC / Blue Team** | Splunk · SIEM · log analysis · alert triage · incident response · threat intelligence · MITRE ATT&CK |
| **Network security** | Wireshark · TCP/IP · DNS · Nmap · traffic analysis |
| **Systems** | Linux · Windows event logging and auditing · Active Directory basics · Docker · Bash · PowerShell |
| **Offensive fundamentals** | Burp Suite · OWASP Top 10 · vulnerability assessment · CTFs in authorized labs |
| **Development** | Python · Flask · FastAPI · TypeScript · React · Node.js · PostgreSQL · Git |
| **Privacy** | LGPD / GDPR fundamentals |

## 📜 Certifications and training

- **Google IT Support Professional Certificate**: in progress
- **Atuação do Encarregado na LGPD** (Data Protection Officer role under Brazil's LGPD): Enap, 15h
- **TryHackMe**: top 6% globally, 78 rooms completed

## 🔬 How I learn

```text
01  Learn the concept
02  Reproduce it in an authorized lab
03  Document the evidence
04  Understand the why
05  Connect attack → impact → detection → mitigation
06  Turn important lessons into projects
```

---

<div align="center">

**Open to SOC Analyst, Security Analyst and IT Support roles: remote, or on-site in Europe.**

</div>
