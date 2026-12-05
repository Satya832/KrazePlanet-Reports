## Title
SQL Injection - GET Parameter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://courses.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The `id` parameter at `https://courses.pwnedbox.site/` appears vulnerable to time-based SQL injection. Appending a single quote to the parameter triggers a MariaDB SQL syntax error, exposing a stack trace and the server-side file path.A request containing a SQL expression with `sleep(10)` returned after approximately 10 seconds. This delay, together with the syntax error, indicates that the supplied parameter affects the database query. A normal-request timing comparison is recommended to confirm the delay under the same conditions.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://courses.pwnedbox.site`.
2. Request the page with a single quote appended to the ID:

   ```text
   https://courses.pwnedbox.site/?id=1'
   ```

3. Observe the MariaDB syntax error and stack trace, including the path `/opt/lampp/htdocs/subdomains/courses/index.php` and line `212`.
4. Send a request to the site using Burp Suite Repeater. Set the request target to the demonstrated time-delay payload:

   ```text
   /?id=11'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z
   ```

5. Send the request and observe the response time. In the demonstrated test, Burp reported approximately **10,195 milliseconds**, and the response returned `HTTP/2 200 OK`.
6. Compare the response time with a normal request and repeat the test to distinguish the induced delay from ordinary network or server latency.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the SQL syntax error and exposed stack trace after a quote is added to `id`.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/8ec632c7-40c3-44ed-937c-520f5d6553de" />

2. The second screenshot shows the time-delay payload in Burp Repeater and the approximately ten-second response time.

<img width="1920" height="1018" alt="2" src="https://github.com/user-attachments/assets/e71155dd-3bf6-47ac-be60-aca18bea8bb6" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can influence a database query through the course ID parameter and induce a delay in the application’s response. The detailed error also exposes the database technology, application file path, and source line number. SQL injection can potentially allow unauthorized access to or manipulation of database information, depending on the query and database account permissions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Use parameterized queries with bound parameters for the `id` value.
2. Validate course IDs server-side as integers within the expected range.
3. Disable detailed database errors and stack traces in responses; log them securely instead.
4. Apply least-privilege permissions to the application’s database account.
5. Add tests for SQL metacharacters and time-delay payloads in query parameters.
