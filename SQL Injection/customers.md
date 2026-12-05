## Title
Blind SQLi - MTN Group
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://customers.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the customer authentication workflow of the application via the `phone_number` POST parameter. Due to insufficient input validation and dynamic SQL construction, user-supplied values are directly concatenated into backend database queries. An unauthenticated attacker can inject conditional delay functions, such as `sleep(10)`, to control database execution flow and force measurable response delays. This vulnerability enables attackers to systematically infer backend schema structures and exfiltrate sensitive application and customer data using blind timing attacks.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Intercept or craft an HTTP POST request targeting `https://customers.pwnedbox.site/index.php` using Burp Suite.
2. Set the request header `Content-Type: application/x-www-form-urlencoded`.
3. Inject the time-delay payload into the `phone_number` parameter within the request body:  
   `phone_number=sat1'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z&pin=1234&submit=Continuar`
4. Send the request and observe that the response is delayed by approximately 10,714 ms (~10 seconds), confirming arbitrary SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing the conditional `sleep(10)` payload in the `phone_number` parameter resulting in a response latency of 10,714 ms.

<img width="1920" height="1021" alt="1" src="https://github.com/user-attachments/assets/a4f9a082-1f8a-4201-91cf-a75e61949728" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically extract sensitive records from the database using blind timing analysis. This exposes customer personal data, phone numbers, account PINs, and underlying administrative credentials, compromising both the confidentiality and integrity of customer records and backend systems.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database lookups involving the `phone_number` field.
2. Validate and sanitize the `phone_number` input to allow only valid numeric/E.164 phone number formats.
3. Ensure no user-supplied values are directly interpolated into backend SQL statements.
4. Configure the application database account with only the minimum privileges required for customer verification.
