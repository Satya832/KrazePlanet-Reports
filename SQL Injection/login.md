## Title
SQL Injection - Login Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://login.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the login authentication mechanism of the target application via the `email` parameter. Due to improper input sanitization and dynamic SQL query construction, unsanitized user input is directly evaluated by the backend database engine. An unauthenticated attacker can inject conditional time-delay functions to force the database to pause execution based on logical conditions. This flaw allows an attacker to systematically infer and extract database schema details, user credentials, and sensitive application data.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the login portal at `https://login.pwnedbox.site/`.
2. Enter the following payload into the **Email** field:  
   `satya2@gmail.com'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`
3. Enter any arbitrary string into the **Password** field.
4. Click the **Login** button and capture the `POST /index.php?view=login` request using a web proxy.
5. Observe that the backend database executes the time-delay command, causing the HTTP response time to take over 10 seconds (~10,239 ms).
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Injected time-based SQL payload into the `Email` parameter on the web login interface.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/75de9aee-1842-4f37-b1b3-b4deb0d86a0d" />

2. Burp Suite HTTP POST request and response log demonstrating a 10,239 ms execution delay.

<img width="1920" height="1023" alt="2" src="https://github.com/user-attachments/assets/eb275ef5-0d0f-4758-a262-0599f3f13817" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this flaw to bypass normal database interaction controls and extract sensitive relational data via inference techniques. This exposes sensitive records including user credentials, administrative hashes, and internal application data, compromising both confidentiality and data integrity across the database layer.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement prepared statements (parameterization) for all authentication and database queries.
2. Ensure no user-supplied values are directly concatenated into the SQL statement string.
3. Enforce strict server-side validation and formatting checks on all input fields prior to database processing.
4. Ensure the underlying database user runs with restricted permissions limited only to required operations.
