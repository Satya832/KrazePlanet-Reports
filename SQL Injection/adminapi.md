## Title
UNION-Based SQLi - Acronis
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://adminapi.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the administrative management API via the `search` query parameter. Because the application dynamically concatenates user-supplied search parameters directly into backend database queries without parameterization, untrusted input is executed directly by the database engine. An attacker possessing valid API access can supply crafted SQL expressions containing conditional delay functions, such as `sleep(10)`, to manipulate the query execution flow. This security flaw enables attackers to infer database schema structures and systematically exfiltrate sensitive administrative and application records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Obtain an authorized session or Bearer token and target the admin pages endpoint at `https://adminapi.pwnedbox.site/index.php?api/admin/pages`.
2. Append the time-delay SQL payload into the `search` query parameter:  
   `search=1'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z`
3. Dispatch the `GET` request using Burp Suite Repeater with the `Authorization: Bearer <token>` header included.
4. Observe that the server delays the response for approximately 11,896 ms (~11 seconds) before returning a `200 OK` JSON response, confirming arbitrary SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing the conditional `sleep(10)` payload injected into the `search` query parameter, resulting in a response latency of 11,896 ms.

![Uploading 1.png…]()

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker with API access can exploit this vulnerability to execute blind timing attacks against the database backend, systematically extracting restricted administrative tables, user credentials, system configuration details, and sensitive organizational records. This compromises backend data confidentiality and integrity, and depending on the database user privileges, can allow further exploitation or complete compromise of the underlying database instance.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce parameterized queries (prepared statements) for all database operations handling the `search` query parameter.
2. Implement strict server-side validation to allow only expected alphanumeric search terms and disallow SQL operators.
3. Ensure application logic never constructs dynamic SQL queries through raw string interpolation.
4. Configure the database user account used by the administrative service with only the minimum privileges necessary to query page records.
