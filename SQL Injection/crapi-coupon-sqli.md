## Title
crAPI - SQL Injection: UNION/Error-Based via apply_coupon coupon_code
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://crapi-coupon-sqli.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the coupon redemption endpoint at `https://crapi-coupon-sqli.pwnedbox.site/workshop/api/shop/apply_coupon`. The application parses the `coupon_code` parameter from the JSON request body and incorporates it directly into backend database queries without adequate parameterization or sanitization. By supplying an inline subquery containing the `sleep()` function, an external user can alter query evaluation and introduce artificial execution delays on the server. The application executes the injected logic and delays the HTTP response for the specified duration, confirming that the database engine directly executes the payload despite returning a client-side error message.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Authenticate to the application and intercept a POST request to `crapi-coupon-sqli.pwnedbox.site/workshop/api/shop/apply_coupon`.
2. Ensure the `Content-Type` header is set to `application/json`.
3. Supply a time-delay blind SQL injection payload in the `coupon_code` JSON parameter: `"1'XOR(select(1)from(select(sleep(10)))a)XOR'Z"`.
4. Forward the request to the server and observe the round-trip response time.
5. Verify that the server response is delayed by approximately 10 seconds (recorded at 10,273 ms), confirming arbitrary query execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing an induced 10-second delay via the injected `coupon_code` parameter:  

<img width="1920" height="1022" alt="1" src="https://github.com/user-attachments/assets/d14eaf43-b3e9-4387-a1f8-63f3287eddf0" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An authenticated user can exploit this vulnerability to systematically extract sensitive records from the database using blind time-based inference techniques. By evaluating the server's response duration to injected conditional logic, an attacker can reconstruct the database schema and exfiltrate sensitive data, including customer details, transaction history, and internal system credentials character by character. Depending on the database service account privileges, this flaw may also be leveraged for broader backend data manipulation.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database operations processing the `coupon_code` parameter.
2. Apply strict server-side input validation and allowlisting to ensure `coupon_code` only contains expected alphanumeric characters.
3. Avoid dynamic SQL construction and string concatenation when parsing JSON body parameters in API controllers.
4. Configure the database user account according to the principle of least privilege to restrict access to unnecessary schema objects and system functions.
