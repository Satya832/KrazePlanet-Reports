## Title
Time-based Blind SQLi via sitemap.xml - ACME Corp Industrial
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://industrial.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability was identified in the sitemap generation endpoint via the hidden `offset` parameter, discovered through parameter mining. Because the application fails to properly parameterize user input or cast parameter values to integer types, untrusted input is evaluated directly within backend SQL statements. An unauthenticated attacker can supply stacked queries or conditional delay logic such as `SLEEP(10)` to manipulate query execution flow. This allows attackers to infer backend database structures, dump table contents, and extract sensitive information through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Discover the hidden query parameter `offset` on `https://industrial.pwnedbox.site/` using parameter discovery tools (e.g., `x8scan`).
2. Construct a `GET` request appending the time-based stacked query payload to the `offset` parameter:  
   `GET /?offset=1%3bSELECT%20IF((8303%3e8302),SLEEP(10),2356)%23 HTTP/2`
3. Send the request via Burp Suite Repeater to the target server.
4. Observe that the server delays the response by approximately 10,253 ms (~10 seconds) before returning the sitemap XML response.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Parameter discovery with `x8scan` successfully identifying the hidden `offset` parameter.

<img width="1920" height="1022" alt="1" src="https://github.com/user-attachments/assets/fbaa65fe-78ed-48c5-9259-81fc2719d01e" />

2. Burp Suite Repeater demonstrating the executed time-delay query resulting in a response latency of 10,253 ms.

<img width="1920" height="1023" alt="2" src="https://github.com/user-attachments/assets/cc85ed70-133d-470a-8ffb-74ea8c131f11" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this flaw to execute blind timing attacks and exfiltrate database records, user tables, and internal system configurations. Furthermore, because the underlying database driver supports stacked queries (executing multiple commands separated by semicolons), the attack surface is significantly increased, potentially enabling unauthorized database record modification, table drops, or administrative command execution based on the user's privilege level.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement prepared statements for all database interactions to ensure input values are treated strictly as literals.
2. Explicitly cast and validate the `offset` parameter as an integer before using it in application logic.
3. Configure the backend database connector to disable stacked query execution if not explicitly required.
4. Restrict database account permissions to minimal read-only access for sitemap generation tasks.
