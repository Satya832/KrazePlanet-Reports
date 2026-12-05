## Title
Time-Based Blind SQLi - Acronis
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://memberships.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the login interface at `https://memberships.pwnedbox.site/index.php`. The application directly incorporates input supplied via the `log` (username) POST parameter into a database query without adequate parameterization or sanitization. By supplying database-specific timing functions such as `sleep()`, the execution flow can be artificially delayed on the server. This behavioral discrepancy confirms that user input is interpreted and executed as code by the underlying database engine.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Intercept or construct an HTTP POST request to `https://memberships.pwnedbox.site/index.php`.
2. Identify the `log` parameter within the application/x-www-form-urlencoded request body.
3. Supply a time-based blind SQL injection payload to the `log` field (e.g., `1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`).
4. Submit the request to the server and monitor the total round-trip response time.
5. Verify that the response is delayed by approximately 10 seconds (recorded at 10,390 ms), confirming arbitrary query execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater request demonstrating a 10-second conditional delay via the `log` parameter:  

<img width="1920" height="1019" alt="1" src="https://github.com/user-attachments/assets/79e10533-aade-43d1-8508-484435600308" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to extract sensitive information from the database through time-based inference techniques. By systematically measuring response times for true/false conditions, an attacker can exfiltrate sensitive data such as user credentials, password hashes, and platform configuration details. Depending on the privileges assigned to the database user, this flaw could potentially lead to full administrative account takeover or deeper compromise of the underlying database infrastructure.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) across all database operations handling user-supplied parameters.
2. Avoid dynamic query construction and raw SQL concatenation within authentication routines.
3. Apply strict server-side validation and sanitization for all input fields prior to database processing.
4. Ensure database user accounts operate under the principle of least privilege to restrict access to system functions and sensitive schema objects.
