## Title
UNION SQLi - U.S. Dept Of Defense
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://ajax.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the application processing endpoint at `https://ajax.pwnedbox.site/index.php`. The backend fails to properly validate and parameterize user input passed to the `entryid` POST parameter during asynchronous request handling. By supplying database-specific conditional delay functions such as `sleep()`, the execution flow can be artificially stalled on the server. This behavioral delay confirms that untrusted input is executed directly by the database engine despite the generic error message returned.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the online application portal at `https://ajax.pwnedbox.site/` and complete a form submission.
2. Intercept the subsequent background HTTP POST request sent to `/index.php`.
3. Locate the `entryid` parameter within the `application/x-www-form-urlencoded` body.
4. Inject a time-delay payload into the parameter: `if(now()=sysdate(),sleep(10),0)`.
5. Send the request and observe that the response time is delayed by approximately 10.5 seconds (10,589 ms).
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Successful completion of the application form prior to backend submission verification:  

<img width="1920" height="964" alt="1" src="https://github.com/user-attachments/assets/bf5870e5-b555-4362-8039-5884daa67cca" />

2. Burp Suite Repeater showing execution of the time-delay payload via the `entryid` parameter:  

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/6d9e4c93-8015-4121-8e52-d67e336d0d50" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this flaw to systematically extract sensitive information from the backend database using time-based inference techniques. By measuring the response duration of conditional queries, an attacker can deduce data character by character, potentially exposing applicant records, user credentials, and internal system configurations. Depending on database user privileges, this vulnerability could also be leveraged to compromise broader backend infrastructure.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) across all database interactions handling the `entryid` parameter.
2. Enforce strict server-side input validation and type checking to ensure `entryid` conforms strictly to expected numeric formats.
3. Avoid raw SQL concatenation within AJAX request handlers and confirmation workflows.
4. Configure the database user account with the principle of least privilege to restrict access to system commands and unnecessary schema data.
