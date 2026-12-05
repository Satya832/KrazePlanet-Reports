## Title
Boolean-blind SQLi - inDrive
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://api.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the REST API routing handler of the application via dynamic path parameters passed to `index.php`. The application directly concatenates URL path segments into backend SQL statements without performing parameterization or data type validation. An unauthenticated attacker can inject arbitrary SQL logic, including conditional execution delays such as `sleep(10)`, directly into the route structure. This flaw enables attackers to manipulate database control flow and systematically exfiltrate sensitive records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Target the API statistics routing endpoint:  
   `https://api.pwnedbox.site/index.php?api/ten-drives/custom-winners/ten_drive_kz_second_weeks/number_trips/1/5/phone/`
2. Replace the numerical path segment (`5`) with the time-delay payload:  
   `if(now()%3dsysdate(),sleep(10),0)`
3. Send the modified `GET` request using Burp Suite Repeater:  
   `GET /index.php?api/ten-drives/custom-winners/ten_drive_kz_second_weeks/number_trips/1/if(now()%3dsysdate(),sleep(10),0) HTTP/2`
4. Observe that the server delays the response for approximately 10,361 ms (~10 seconds) before returning a `200 OK` JSON response.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Intruder session targeting the API path parameters.

<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/7adfabc3-788f-455d-8cdd-984c289536be" />

2. Burp Suite Repeater demonstrating the time-delay execution with a response latency of 10,361 ms.

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/50d9f4c4-5627-457b-aa6c-8ad45c80028f" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to execute blind timing attacks against the database backend. This allows attackers to map internal schemas, harvest confidential winner statistics, user records, and administrative credentials, leading to a critical compromise of application data confidentiality and system integrity.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce parameterized queries for all database lookups that rely on API routing parameters.
2. Cast and validate numeric route parameters as integers before passing them into backend logic.
3. Implement strict routing filters and regex validation to disallow unexpected characters or SQL syntax in URL paths.
4. Configure backend database user accounts with only the minimum read privileges required for API queries.
