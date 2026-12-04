# Active-Footprinting

# Lab Report: Active Reconnaissance & Vulnerability Assessment

## 1. Target Setup (Victims)
- **Application Name:** OWASP Juice Shop (`bkimminich/juice-shop`)
- **Deployment Method:** Local Docker container mapped to host port `3000`
- **Target URL:** `http://localhost:3000`
- **Technology Stack:**
  - **Frontend:** AngularJS
  - **Backend:** Node.js / Express framework
  - **Database:** SQLite (embedded)
- **Scope:** Local web application environment intended for vulnerability assessment and security training.

## 2. Own Hosts (Attacker)
- **Attacking Host:** Local Linux Virtual Machine (Kali/Ubuntu environment)
- **Interface / IP:** Local loopback (`127.0.0.1` / `localhost`)
- **Tools & Utilities Utilized:**
  - **Nmap:** Port scanning (`-sV`) for service and version detection on port `3000`.
  - **WhatWeb & Nikto:** Web technology fingerprinting and misconfiguration analysis.
  - **Gobuster:** Directory and content enumeration (`dir` mode with standard wordlists).
  - **Web Browser:** Manual interactive testing for input validation and authentication controls.

## 3. Findings, Evidence, Limitations (Interpretation/Analysis)

### A. Reconnaissance & Fingerprinting Findings
- **Open Ports & Services:** Nmap confirmed port `3000/tcp` open, running an HTTP service backed by Node.js and Express.
- **Framework Identification:** WhatWeb and Nikto verified the presence of an AngularJS single-page application framework and standard Express HTTP headers.
- **Directory Mapping:** Gobuster enumeration successfully uncovered standard application endpoints, static assets, and auxiliary resource paths.

### B. Vulnerability Findings (Authentication Bypass / SQL Injection)
- **Vulnerability Type:** SQL Injection (SQLi) / Authentication Bypass
- **Affected Endpoint:** `http://localhost:3000/#/login` (Email input field)
- **Evidence:** Submitting input to the login email field bypassed database query validation in vulnerable constructs. The application evaluated the condition, returning a valid user session token and logging the tester into the application with administrative privileges (`admin@juice-sh.op`).
- **Risk Impact:** Critical. Complete compromise of authentication controls, allowing unauthorized account takeover and administrative access.

### C. Limitations
- **Environment Scope:** Testing was strictly confined to a local sandboxed Docker instance. External network factors, firewalls, Web Application Firewalls (WAFs), and reverse proxy configurations were not part of this evaluation.
- **Attack Surface:** Assessment focused primarily on active network reconnaissance and black-box web application exploitation rather than white-box static code analysis (SAST).


![Docker Run Juice Shop](docker%20run%20juice%20shop%201.png)
![Nmap Scan](nmap%20scan%202.png)
![WhatWeb Scan](whatweb%20scan.png)
![Nikto Scan](nikto%20scan.png)
![Gobuster Scan](gobuster%20scan.png)
