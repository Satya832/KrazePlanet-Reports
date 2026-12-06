## Title
Blind SQL Injection via Parameter name - Executive Dashboard
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://executive.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the query routing mechanism at `https://executive.pwnedbox.site/`. During parameter handling, the application directly incorporates user-supplied query parameter keys into backend dynamic SQL queries without sanitization or parameterization. By supplying database timing functions such as `sleep()` as the parameter name itself, an external attacker can manipulate query execution flow directly on the database engine. The server executes the injected command and delays the HTTP response by over 10 seconds while still returning the standard dashboard interface, confirming arbitrary SQL execution.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Identify parameter discovery behavior on `https://executive.pwnedbox.site/` using a parameter discovery tool (e.g., x8scan).
2. Intercept or construct an HTTP GET request targeting `https://executive.pwnedbox.site/`.
3. Inject a time-delay payload directly into the query parameter name position: `/?if(now()=sysdate(),sleep(10),0)=x8scan1`.
4. Send the request and monitor the total round-trip response duration.
5. Verify that the server response is delayed by approximately 10.3 seconds (recorded at 10,322 ms) before the dashboard content is returned.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Parameter discovery output identifying dynamic query parameter handling on the target:  

<img width="1920" height="984" alt="1" src="https://github.com/user-attachments/assets/2e2d8166-8b67-4dd1-aabd-dd24aecdb4c7" />

2. Burp Suite Repeater demonstrating an induced 10-second delay executed via the injected parameter name:

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/0b04b902-8c26-4e50-b3e1-16ef9b18a3fc" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically extract sensitive records from the database using blind time-based inference techniques. By evaluating differences in response times to conditional boolean queries injected into parameter names, an attacker can enumerate database structures, executive portfolio data, and administrative credentials character by character. Depending on the privileges granted to the underlying database user, this flaw could potentially lead to full backend database compromise.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) and avoid dynamic SQL query construction based on parameter keys or names.
2. Enforce strict server-side allowlisting for accepted query parameter names prior to passing inputs into backend logic.
3. Reject or discard requests containing unexpected, malformed, or unapproved query string parameters.
4. Restrict backend database service account privileges according to the principle of least privilege.
