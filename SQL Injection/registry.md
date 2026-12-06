## Title
Blind SQL Injection via PATH_INFO - Industrial Asset Registry
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://registry.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the asset registry routing mechanism at `https://registry.pwnedbox.site/index.php`. The backend application directly incorporates data extracted from the URL path (PATH_INFO) into dynamic SQL queries without adequate sanitization or query parameterization. By appending database timing functions such as `-sleep(10)` directly into the URL path segment, an external attacker can manipulate query execution flow on the server. The application executes the injected database command and artificially delays the HTTP response by over 10 seconds, confirming arbitrary SQL execution.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the asset details endpoint at `https://registry.pwnedbox.site/index.php?id=10` and observe normal rendering of asset records.
2. Intercept or construct an HTTP GET request to `https://registry.pwnedbox.site/index.php`.
3. Append a time-delay SQL payload directly into the URI path following the script name: `/index.php/-sleep(10)?id=10`.
4. Send the modified request and monitor the total round-trip response duration.
5. Verify that the response is delayed by approximately 10.5 seconds (recorded at 10,548 ms), confirming arbitrary query execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Asset Registry interface displaying standard equipment data for asset `id=10`:  

<img width="1920" height="963" alt="1" src="https://github.com/user-attachments/assets/13dae76b-1bc8-421b-9754-5c42a8ebfe17" />

2. Burp Suite Repeater showing an induced 10-second response delay via the injected URI path:

<img width="1920" height="1019" alt="2" src="https://github.com/user-attachments/assets/decb3eca-70fe-4bb7-9eea-9da4c967ac7c" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically extract sensitive records from the backend database using time-based blind inference techniques. By evaluating differences in response times to conditional boolean queries, an attacker can dump the entire database schema, confidential asset information, and administrative credentials character by character. Depending on the privileges granted to the underlying database user, this flaw could potentially lead to full backend database compromise.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) across all database operations that process URL routing and path inputs.
2. Avoid concatenating raw URI paths, route slugs, or `$_SERVER['PATH_INFO']` variables directly into dynamic SQL queries.
3. Apply strict server-side allowlisting and input validation to verify that URL routing parameters contain only expected alphanumeric characters.
4. Configure database user accounts according to the principle of least privilege to restrict access to system commands and unnecessary schema objects.
