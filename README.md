# Web Application VAPT – Stored XSS (DVWA)

## Category
Cybersecurity / Web Application Security

## Environment
- Attacker Machine: Kali Linux (VMware)
- Target Machine: Metasploitable 2
- Vulnerable Application: DVWA
- Target URL: http://172.26.22.135/

## Project Description
This project demonstrates a structured Vulnerability Assessment & Penetration Test (VAPT) focused on identifying and exploiting a **Stored Cross-Site Scripting (XSS)** vulnerability in a deliberately vulnerable web application (DVWA).

The assessment follows OWASP Top 10 methodology and simulates a real-world penetration testing workflow.

## Vulnerability Identified
- Stored Cross-Site Scripting (XSS)
- OWASP Top 10: A07 – Cross-Site Scripting

## Tools Used
- Manual Testing (Browser)
- Burp Suite (Request Interception)
- Kali Linux Toolset

## Key Outcomes
- Successful injection of persistent JavaScript payload
- Confirmation of server-side input handling flaw
- Risk severity analysis and remediation recommendations documented

## Disclaimer
This project was conducted in a controlled lab environment for educational purposes only. No testing was performed on live or unauthorized systems.
