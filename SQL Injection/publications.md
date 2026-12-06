## Title
String SQLi - U.S. Dept Of Defense
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://publications.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the publication lookup endpoint at `https://publications.pwnedbox.site/index.php`. The backend application directly concatenates untrusted input from the `pub_group_id` GET query parameter into dynamic SQL queries without adequate parameterization or sanitization. By supplying an inline subquery containing the `sleep()` function, an external user can alter query execution and introduce artificial processing delays on the server. The application successfully executes the injected logic and delays the HTTP response while still returning the requested publication record, confirming query execution.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Send an HTTP GET request to `https://publications.pwnedbox.site/index.php`.
2. Locate the `pub_group_id` parameter within the URL query string.
3. Supply a time-delay subquery payload into the parameter: `'+(select*from(select(sleep(10)))a)+'`.
4. Forward the request and monitor the total round-trip response duration.
5. Verify that the response is delayed by approximately 10.5 seconds (10,587 ms) before returning the JSON data.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing an induced 10-second delay via the injected `pub_group_id` parameter: 

<img width="1920" height="1019" alt="1" src="https://github.com/user-attachments/assets/ab6b4ce6-a768-441e-9f95-99636be9be65" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically extract data from the database using blind time-based inference techniques. By evaluating the server's response time to injected conditional statements, an attacker can enumerate the database schema and exfiltrate sensitive publication records, restricted research documents, and administrative credentials character by character. Depending on the privileges granted to the database user, this flaw may also be leveraged for broader database compromise.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database interactions handling the `pub_group_id` parameter.
2. Enforce strict server-side input validation and allowlisting to ensure `pub_group_id` strictly matches expected alphanumeric formats (e.g., regex `^[A-Za-z0-9_-]+$`).
3. Avoid dynamic SQL construction and string concatenation when processing URL query parameters.
4. Configure the database user account according to the principle of least privilege to restrict access to sensitive schema objects and system functions.
