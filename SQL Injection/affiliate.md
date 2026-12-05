## Title
Referer Header Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://affiliate.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability was identified in the request processing routine of the target application via the `Referer` HTTP header. The backend application captures and queries or logs the incoming `Referer` header value directly within a database statement without proper sanitization or parameterization. An unauthenticated attacker can supply crafted SQL functions containing time delays, such as `sleep(10)`, which are evaluated directly by the underlying database engine. This flaw enables attackers to alter database execution logic and systematically exfiltrate data through blind inference techniques.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Intercept a standard `GET /` request directed to `https://affiliate.pwnedbox.site/` using Burp Suite.
2. Modify the `Referer` request header to include the time-based SQL payload:  
   `Referer: https://pwnedbox.site/1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`
3. Send the modified request to the server.
4. Observe that the server delays its response by approximately 10,236 ms (~10 seconds), confirming SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing the time-based blind SQL injection executed via the `Referer` header, resulting in a response time of 10,236 ms.

<img width="1920" height="1023" alt="1" src="https://github.com/user-attachments/assets/0b3b45d9-6f9f-4630-afd7-8d293a79ea21" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to perform blind data exfiltration, systematically dumping database tables, schemas, user credentials, and internal affiliate records. Because the vulnerability resides in an HTTP header, it can easily evade basic input filters that focus solely on URL parameters and POST bodies, compromising overall database confidentiality and data integrity.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries for any database operation that logs, processes, or references HTTP header values.
2. Ensure header values like `Referer` are never concatenated directly into raw SQL commands.
3. Validate that HTTP header values conform to expected URL formats and character sets prior to processing.
4. Restrict the backend database user permissions strictly to the minimum operations required.
