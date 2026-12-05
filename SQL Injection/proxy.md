## Title
X-Forwarded-For Header Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://proxy.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the request logging mechanism of the application via the `X-Forwarded-For` HTTP header. The backend server captures client IP addresses from this header and concatenates them directly into database queries without proper parameterization or input sanitization. An unauthenticated attacker can manipulate this header by supplying SQL statements with conditional delay functions like `sleep(10)`. Because the backend database executes these injected instructions directly, an attacker can infer data bit-by-bit to exfiltrate sensitive records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
A Time-Based Blind SQL Injection vulnerability exists in the request logging mechanism of the application via the `X-Forwarded-For` HTTP header. The backend server captures client IP addresses from this header and concatenates them directly into database queries without proper parameterization or input sanitization. An unauthenticated attacker can manipulate this header by supplying SQL statements with conditional delay functions like `sleep(10)`. Because the backend database executes these injected instructions directly, an attacker can infer data bit-by-bit to exfiltrate sensitive records through blind timing analysis.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater `https://proxy.pwnedbox.site/` showing the time-delay payload injected into the `X-Forwarded-For` header resulting in a response latency of 10,225 ms.

<img width="1920" height="1022" alt="1" src="https://github.com/user-attachments/assets/f3c7782c-fac1-40b0-bc3a-55bba4c66b0c" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to perform blind database extraction, systematically harvesting sensitive information such as administrator credentials, user tables, and internal database schemas. Because the injection originates within an HTTP header rather than traditional input fields, it frequently circumvents basic input sanitizers and web application firewalls, compromising backend data confidentiality and database integrity.

## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce parameterized queries (prepared statements) for all database operations that store or query HTTP header values.
2. Validate that values received in the `X-Forwarded-For` header strictly match valid IPv4 or IPv6 formats before processing.
3. Ensure dynamic SQL statements never interpolate raw header data into query strings.
4. Configure the application database account with only the minimal permissions required for logging and read access.
