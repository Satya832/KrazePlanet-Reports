## Title
INSERT SQL Injection - Comment System
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://reviews.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based SQL Injection vulnerability was identified in the comment submission feature of the application via the `comment` parameter. Due to the lack of parameterized queries, user-supplied comment input is concatenated directly into a backend MySQL `INSERT` statement. This allows an attacker to inject arbitrary SQL statements, including conditional delay functions such as `sleep(10)`, which execute directly on the database engine. In addition to forced time delays, improper error handling triggers verbose `mysqli_sql_exception` stack traces disclosing internal query logic and server file paths.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the reviews page at `https://reviews.pwnedbox.site/index.php`.
2. Locate the "Leave a Reply" comment section.
3. Enter the payload into the comment field:  
   `1'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z`
4. Click on **Post Comment** and capture the `POST /index.php` request using Burp Suite.
5. Forward the request and observe the server taking ~10,299 ms to complete execution, accompanied by a database error stack trace.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Injected time-delay SQL payload into the comment reply field on the review page.

<img width="1920" height="966" alt="1" src="https://github.com/user-attachments/assets/a4db3a7f-e9b6-4340-b362-eb34dea83d9b" />

2. Intercepted POST request in Burp Suite showing a 10,299 ms response delay and a backend `mysqli_sql_exception` disclosure.

<img width="1920" height="1024" alt="2" src="https://github.com/user-attachments/assets/12166188-870a-46d0-80aa-7f9ea17b697b" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this flaw to systematically exfiltrate sensitive data from the database using blind inference techniques, potentially compromising credentials, personal data, and internal tables. Furthermore, because raw database errors are exposed to the user, an attacker gains immediate visibility into query structure and internal file paths (`/opt/lampp/htdocs/...`), facilitating further targeted exploitation and unauthorized data manipulation.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Replace dynamic SQL strings in `INSERT` statements with parameterized queries using PDO or MySQLi prepared statements.
2. Turn off verbose error output (`display_errors = Off`) in PHP production configurations to prevent internal query disclosure.
3. Sanitize and validate all user-submitted text fields before processing database logic.
4. Restrict application database user permissions to only the essential tables and operations required.
