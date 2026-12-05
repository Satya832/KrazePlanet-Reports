## Title
Time-based Blind SQLi - GSA Bounty
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://collector.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the request logging routine of the application via the `User-Agent` HTTP header. The backend server captures the client browser's User-Agent string and concatenates it directly into database queries without adequate parameterization or input sanitization. An unauthenticated attacker can supply crafted SQL statements containing time-delay functions like `sleep(10)` to alter the database execution flow. This security flaw enables attackers to systematically infer internal schema details and extract sensitive database records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Intercept a standard `GET /index.php?url=https://data.gov/samples/states.csv` request to `https://collector.pwnedbox.site/` using Burp Suite.
2. Modify the `User-Agent` request header by appending the time-delay payload:  
   `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.01'XOR(select(1)from(select(sleep(10)))a)XOR'Z`
3. Send the modified request to the target server via Burp Suite Repeater.
4. Observe that the server delays the response for approximately 10,412 ms (~10 seconds), confirming arbitrary SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing the time-delay payload injected into the `User-Agent` header resulting in a response latency of 10,412 ms.

<img width="1920" height="1025" alt="1" src="https://github.com/user-attachments/assets/57cc7efc-58c4-4959-99d4-84e3e2cb0d51" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to perform blind timing-based data exfiltration against the database engine, exposing sensitive internal tables, user credentials, and database schemas. Because injection via HTTP headers frequently bypasses conventional parameter-focused web application firewalls and client-side sanitizers, attackers can compromise overall database confidentiality and data integrity undetected.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database operations that store or log HTTP header values.
2. Ensure headers such as `User-Agent` are strictly bound as query parameters rather than dynamically concatenated.
3. Sanitize and strip non-standard SQL control characters from incoming HTTP headers prior to persistence.
4. Restrict database service account privileges to the minimum required for application logging functionality.
