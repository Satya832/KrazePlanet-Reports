## Title
Time-Based Blind SQLi - Automattic
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://moderation.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists on the target host via the hidden `acctid` parameter, which was identified during parameter discovery. The backend application directly concatenates user input from this parameter into database queries without proper sanitization or parameterization. An unauthenticated attacker can supply time-delay functions such as `sleep(10)` to alter query execution flow and force measurable server response pauses. This flaw enables attackers to extract database structures, user records, and sensitive operational data through blind inference.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Discover the hidden query parameter `acctid` on `https://moderation.pwnedbox.site` using a parameter discovery tool like `x8scan`.
2. Construct a `GET` request appending the time-based payload to the parameter:  
   `GET /acctid=if(now()%3dsysdate(),sleep(10),0) HTTP/2`
3. Send the request via Burp Suite Repeater to `https://moderation.pwnedbox.site`.
4. Observe that the server delays the response for approximately 10,236 ms (~10 seconds) before returning the JSON response.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Parameter mining execution via `x8scan` successfully identifying the hidden `acctid` parameter.

<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/4427f2eb-e16b-4d8a-a03b-c66da2710417" />

2. Burp Suite Repeater showing the conditional `sleep(10)` payload triggering a response time of `10,236 ms`.

<img width="1920" height="1023" alt="2" src="https://github.com/user-attachments/assets/75667ecb-987b-4a60-8ee2-d40cf5f5ee58" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically dump sensitive database contents, including user credentials, account moderation logs, and internal configurations through timing-based extraction techniques. This completely compromises the confidentiality of stored data and can serve as a pivot point for further unauthorized operations depending on database privileges.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries for all operations referencing the `acctid` parameter.
2. Enforce strict type validation to ensure the parameter only accepts expected alphanumeric or integer values.
3. Never dynamically concatenate query parameters into backend database queries.
4. Restrict database user privileges to minimize potential exposure in case of an injection flaw.
