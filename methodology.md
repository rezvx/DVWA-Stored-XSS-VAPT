# Testing Methodology

The vulnerability assessment followed a structured approach aligned with OWASP testing guidelines.

## 1. Environment Validation
- Verified network connectivity between Kali Linux and Metasploitable 2
- Confirmed DVWA accessibility via browser

## 2. Application Configuration
- Logged into DVWA using default credentials
- Set DVWA security level to LOW to observe baseline vulnerabilities

## 3. Vulnerability Identification
- Navigated to the Stored XSS module
- Identified input fields accepting unsanitized user input

## 4. Exploitation
- Injected JavaScript payload into persistent input fields
- Observed execution on page load and refresh

## 5. Validation
- Confirmed persistent execution across sessions
- Captured proof-of-concept screenshots
