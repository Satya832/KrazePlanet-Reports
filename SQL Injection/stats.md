## Title
User-Agent Header Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://stats.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the contact form submission handler via the `message` parameter. The backend PHP script directly concatenates user input into an `INSERT` statement without adequate sanitization or query parameterization. By supplying conditional SQL execution functions such as `sleep(10)`, an unauthenticated user can manipulate the database control flow and cause noticeable server response delays. Additionally, verbosely configured error reporting discloses a `mysqli_sql_exception` stack trace that exposes internal database structure and absolute server file paths.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the contact page at `https://stats.pwnedbox.site/`.
2. Populate the required inquiry fields and locate the **Message** text area.
3. Inject the time-based SQL payload into the `message` parameter:  
   `sat1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`
4. Click **Send Message** and intercept the `POST /index.php` request using Burp Suite.
5. Send the request and observe the server response delay of approximately 10,330 ms along with the exposed database error.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Injected payload within the **Message** field on the KrazePlanet contact form.

<img width="1920" height="966" alt="1" src="https://github.com/user-attachments/assets/5b495b86-2630-4c25-a4ef-787982f140ea" />

2. Burp Suite Repeater displaying an execution delay of `10,330 ms` accompanied by a raw `mysqli_sql_exception` stack trace.

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/936aaec0-7154-463e-916c-3977132e4be4" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this flaw using blind inference techniques to systematically extract database contents, including client inquiries, user credentials, and internal operational data. The verbose error disclosure exacerbates the risk by revealing internal query architecture and the underlying file path (`/opt/lampp/htdocs/subdomains/stats/index.php`), which provides critical structural intelligence for broader targeting and compromise of the underlying infrastructure.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries for all `INSERT` statements to strictly separate user input from SQL code execution.
2. Set `display_errors = Off` in the production `php.ini` configuration to prevent database and file path disclosure.
3. Sanitize and validate all user-supplied text parameters on the server side prior to processing.
4. Ensure the database user account operates with only the minimum privileges required to insert records.
