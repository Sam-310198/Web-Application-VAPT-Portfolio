# 🛡️ Web Application Penetration Testing (VAPT) Portfolio

Welcome to my Cybersecurity & Application Security portfolio. I specialize in manual and automated vulnerability assessments aligned with **OWASP Top 10** standards to help businesses secure their web applications and APIs before attackers exploit them.

---

## 🔍 Featured Security Assessment: OWASP Juice Shop VAPT
Performed a full-scope grey-box penetration test on a containerized web application environment, identifying **7 critical/high-severity vulnerabilities** across authentication, access control, API endpoints, and business logic.

| # | Vulnerability Category | OWASP Top 10 Mapping | Severity | Tools Used |
|---|---|---|---|---|
| 1 | **SQL Injection (Authentication Bypass)** | A03:2021 – Injection | Critical | Burp Suite, Manual Payload |
| 2 | **Broken Access Control (IDOR in Basket API)** | A01:2021 – Broken Access Control | High | Burp Suite Repeater |
| 3 | **DOM-Based Cross-Site Scripting (XSS)** | A03:2021 – Injection | High | Browser DevTools |
| 4 | **Sensitive File & Directory Exposure (`/ftp`)** | A05:2021 – Security Misconfiguration | High | FFUF, Wordlists |
| 5 | **Hidden Administrative Route Discovery** | A01:2021 – Broken Access Control | High | JS Source Code Analysis |
| 6 | **Privilege Escalation (Mass Assignment via API)** | A01:2021 – Broken Access Control | Critical | Burp Suite Proxy & Repeater |
| 7 | **Business Logic Flaw (Negative Quantity Manipulation)** | A04:2021 – Insecure Design | High | Burp Suite Repeater |

---

## 🛠️ Core Technical Skills & Toolset
* **Web & API Pentesting:** Burp Suite, OWASP ZAP, Postman, FFUF, Gobuster, Nikto
* **Network & Traffic Analysis:** Nmap, Wireshark, Netcat
* **Operating Systems & Containers:** Kali Linux, Windows, Podman / Docker
* **Reporting & Remediation:** Executive & Technical VAPT Reports, CVSS v3.1 Scoring, Code-Level Fix Recommendations

---

## 📄 Full VAPT Assessment Report
👉 **[Download / View Complete Technical VAPT Report (PDF)](./VAPT_Assessment_Report.pdf)** *(Upload your generated PDF report to this repository with this exact filename)*

---

## 📫 Available for Freelance & Security Audits
Looking for a security audit of your website, e-commerce store, or REST API?
* **Services:** Web App VAPT, API Security Testing, OWASP Top 10 Audit, Vulnerability Remediation Verification
