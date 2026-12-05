## Title
Time-Based Blind SQLi - Rocket.Chat
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://events.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the event tracking mechanism of the application via the `new` query parameter. Because the application dynamically concatenates user-supplied telemetry parameters directly into backend database queries without sanitization or parameterization, untrusted input is evaluated by the database engine. An unauthenticated attacker can supply crafted SQL functions like `sleep(10)` to alter query execution flow and cause measurable response delays. This flaw allows external attackers to infer backend database schemas and systematically extract sensitive telemetry and application records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Capture or construct an event tracking request directed to `https://events.pwnedbox.site/index.php?addstats`.
2. Locate the `new` parameter within the query string.
3. Replace the `new` parameter value with the time-delay payload:  
   `if(now()%3dsysdate(),sleep(10),0)`
4. Dispatch the request using Burp Suite Repeater:  
   `GET /index.php?addstats&callback=json757164927956184&guid=ed492643-c2e1-449a-95fb-8d8d2a80f82a&sid=8cc8e4c5-8eb7-4c62-8c83-501897936681&url=https%3A%2F%2Frocket.chat%2F&agile=8pat9ou8gh0thqd8dlgctje3go&new=if(now()%3dsysdate(),sleep(10),0)&ref=&domain=rocket.chat HTTP/2`
5. Observe that the server delays the response by approximately 10,569 ms (~10 seconds) before returning the JSONP response, confirming arbitrary SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Intercepted analytics tracking request in Burp Suite Proxy displaying the `new` parameter.

<img width="1920" height="1023" alt="1" src="https://github.com/user-attachments/assets/3641d524-5fa3-4c78-8fb8-f4d6450ebe34" />

2. Burp Suite Repeater confirming the time-based injection payload with an execution delay of `10,569 ms`.

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/66dd44fe-c528-42b8-ab28-edb594bda522" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to execute blind timing attacks against the backend database engine. This allows malicious actors to systematically dump database records, compromising user telemetry data, session tracking tokens, internal configuration settings, and database credentials. This completely compromises backend confidentiality and could serve as an entry point for wider infrastructure compromise depending on database permissions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce parameterized queries (prepared statements) for all database transactions handling event telemetry.
2. Validate and cast the `new` parameter strictly as an integer or boolean value before query execution.
3. Ensure query parameters from GET requests are never concatenated directly into SQL statements.
4. Restrict database account permissions to the minimal write/read access required for analytics logging.
