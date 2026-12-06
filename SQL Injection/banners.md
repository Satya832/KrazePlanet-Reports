## Title
Blind SQLi - Zomato
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://banners.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A time-based blind SQL injection vulnerability was identified in the banner retrieval endpoint at `https://banners.pwnedbox.site/index.php`. The backend application directly incorporates input from the `res_id` POST parameter into dynamic SQL statements without adequate parameterization or sanitization. By supplying database timing functions such as `sleep()`, an external user can introduce intentional execution delays within the database process. This confirms that user-supplied input is parsed and executed directly as database commands despite generic application-level error responses.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the restaurant offers page at `https://banners.pwnedbox.site/`.
2. Locate the "Flat 20% Off on Dine-In" offer and click the "Get Code" button.
3. Intercept the resulting HTTP POST request directed to `/index.php`.
4. Supply a time-delay injection payload into the `res_id` parameter: `if(now()=sysdate(),sleep(10),0)`.
5. Send the request and observe that the response is delayed by approximately 10 seconds (10,269 ms).
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Target interface displaying the "Get Code" action used to fetch offer banners:  

<img width="1920" height="972" alt="1" src="https://github.com/user-attachments/assets/032d9862-db3f-480c-b4db-69e69d1fc2e9" />

2. Burp Suite Repeater showing an induced 10-second delay via the injected `res_id` parameter:

<img width="1906" height="1022" alt="2" src="https://github.com/user-attachments/assets/da2e9e69-9ccb-4b0d-8396-2cb08222ff2c" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to systematically extract sensitive information from the database through blind time-based inference. By measuring the server's response time to conditional logic statements, an attacker can reconstruct full database contents character by character, including business data, user credentials, and internal system configurations. Depending on database user permissions, this could lead to wider system exposure and potential lateral movement across backend infrastructure.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database operations utilizing the `res_id` parameter.
2. Enforce strict server-side type casting and input validation to verify that `res_id` contains only integer values.
3. Eliminate raw SQL string concatenation across all API and banner data retrieval routines.
4. Restrict backend database service account privileges according to the principle of least privilege.
