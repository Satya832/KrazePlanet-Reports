## Title
Blind SQL Injection via Filename - University Course Catalog
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://academic.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the routing logic at `https://academic.pwnedbox.site/`. The application parses the request URI and incorporates the path segment directly into backend database queries without adequate sanitization or parameterization. By injecting database sleep commands such as `-sleep(10)` directly into the path before the `.php` extension, an external attacker can alter query execution flow on the server. The application executes the injected database command and delays the HTTP response by over 10 seconds while still serving the requested course catalog data, confirming SQL injection.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to `https://academic.pwnedbox.site/index.php?id=10` to view a valid course entry.
2. Intercept or construct an HTTP GET request directed to `academic.pwnedbox.site`.
3. Modify the URI path to include a time-based injection payload: `/-sleep(10).php?id=10`.
4. Send the request and monitor the total round-trip response duration.
5. Verify that the response is delayed by approximately 10.3 seconds (recorded at 10,364 ms) before returning the normal page content.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Academic Portal interface displaying standard course information for `id=10`:  

<img width="1920" height="968" alt="1" src="https://github.com/user-attachments/assets/73e4a940-c02c-403a-95d9-608be1cab069" />

2. Burp Suite Repeater showing an induced 10-second response delay via the injected URI path segment:  

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/1d167143-f109-46fe-a5f4-69680f27e9d3" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically extract sensitive records from the database using blind time-based inference techniques. By evaluating server response times to conditional boolean queries, an attacker can reconstruct the database schema and exfiltrate confidential academic records, student details, and administrative credentials character by character. Depending on the privileges granted to the database user, this flaw could potentially lead to full backend database compromise.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database operations handling request paths or routing variables.
2. Avoid concatenating routing paths, script names, or server URI variables directly into dynamic SQL queries.
3. Enforce strict server-side input validation and allowlisting on all URL path segments prior to database interaction.
4. Restrict database user account permissions according to the principle of least privilege.
