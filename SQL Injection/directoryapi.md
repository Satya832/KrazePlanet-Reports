## Title
UNION-based SQLi - IntenseDebate
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://directoryapi.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the comment directory endpoint of the application via the `siteId` query parameter. Due to insufficient input sanitization and dynamic SQL query assembly, unsanitized user input is concatenated directly into the backend database query. An unauthenticated attacker can supply arbitrary conditional functions, such as `sleep(10)`, to manipulate the query execution flow and cause intentional server response delays. This flaw allows external attackers to infer backend database contents and systematically dump sensitive schema and record data through blind timing inference.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to or target the directory endpoint at `https://directoryapi.pwnedbox.site/index.php`.
2. Construct a `GET` request appending the time-delay payload to the `siteId` parameter:  
   `GET /index.php?siteId=if(now()%3dsysdate(),sleep(10),0) HTTP/2`
3. Dispatch the request using Burp Suite Repeater.
4. Observe that the server delays the response for approximately 10,630 ms (~10 seconds) before returning a `200 OK` status, confirming arbitrary SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater displaying an HTTP response delay of `10,630 ms` caused by the injected sleep payload in the `siteId` parameter.

<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/99464eeb-4f88-45a8-b46c-975cccf07796" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this flaw to perform blind data exfiltration against the database engine. Through automated timing inference, attackers can extract sensitive database tables, comment histories, user accounts, and administrative credentials. This compromises the confidentiality and integrity of backend data and exposes the internal architecture of the database layer to further exploitation.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement prepared statements for all database operations referencing the `siteId` parameter.
2. Cast and validate the `siteId` parameter strictly as an integer prior to database execution.
3. Ensure application logic does not dynamically interpolate user input into SQL commands.
4. Configure the application database account with only the minimum privileges required for directory queries.
