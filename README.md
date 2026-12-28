# VAPT Practice Reports

A couple of pentest reports I wrote after testing two intentionally vulnerable apps — crAPI and DVWA. Doing this as part of daily practice while job hunting for SOC analyst and VAPT roles.

## crAPI

Tested the Completely Ridiculous API locally and found 5 confirmed bugs: BOLA on the service report endpoint, a negative-quantity business logic flaw that lets you inflate your account balance, a legacy API version that bypasses OTP rate limiting (leads to full account takeover), an SSRF in the mechanic contact flow, and a mass assignment bug on order returns.

[Read the report](./crapi-vapt/CRAPI_Penetration_Testing_Report.pdf)

## DVWA

Ran through DVWA at Medium security level and documented 6 issues — brute force, command injection, reflected and stored XSS, SQL injection, and file upload leading to code execution.

[Read the report](./dvwa-vapt/DVWA_Penetration_Testing_Report.pdf)

---

Tools used: Burp Suite (Repeater, Intruder, Collaborator), browser dev tools. Methodology follows OWASP API Security Top 10 and the Web Security Testing Guide where relevant.

Both apps are deliberately vulnerable and meant for this kind of testing, so nothing here involved unauthorized access.
