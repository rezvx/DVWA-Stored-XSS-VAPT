# Vulnerability Details – Stored XSS

## Vulnerability Type
Stored Cross-Site Scripting (XSS)

## OWASP Category
A07 – Cross-Site Scripting

## Description
The application stores user-supplied input without proper validation or output encoding. Malicious JavaScript injected into input fields is permanently stored in the backend database and executed whenever the affected page is loaded.

## Proof of Concept
Injected payload:

```html
<script>alert('Stored XSS')</script>
