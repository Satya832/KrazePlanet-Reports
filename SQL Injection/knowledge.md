## Title
Time-Based Blind SQLi - U.S. Dept Of Defense
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://knowledge.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the research publications search functionality via the multipart `authors` parameter. Because the application fails to properly parameterize user input before incorporating it into backend MySQL queries, untrusted input is evaluated directly by the database engine. An unauthenticated attacker can supply crafted SQL subqueries containing delay functions such as `sleep(10)` to alter control execution flow. This vulnerability enables attackers to systematically infer internal schema details and extract sensitive publication or system records via blind timing inference.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the publications module at `https://knowledge.pwnedbox.site/`.
2. Locate the "Search Publications" form and specify a year (e.g., `2017`).
3. Intercept the search submission in Burp Suite (`POST /index.php` with `multipart/form-data`).
4. Replace the `authors` parameter value with the following payload:  
   `1'XOR(select(1)from(select(sleep(10)))a)XOR'Z`
5. Send the request and observe a response execution delay of approximately 10,266 ms (~10 seconds).
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Publications search interface highlighting the vulnerable `AUTHOR(S)` input field.

<img width="1920" height="968" alt="1" src="https://github.com/user-attachments/assets/f857ad30-5ce4-4975-9fc5-639c42944d76" />

2. Burp Suite Repeater showing the multipart POST request with the time-delay payload resulting in a 10,266 ms response time.

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/98476bbe-6c96-4ed0-bb73-7091faad9c07" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to execute blind inference attacks against the backend database, enabling complete extraction of restricted publications, internal user credentials, and sensitive metadata. This directly undermines data confidentiality and integrity, and depending on database server configurations, could potentially be leveraged to access adjacent databases on the server.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement prepared statements for all dynamic SQL queries processing multipart form parameters.
2. Ensure input from the `authors` field is bound strictly as data and never interpolated into SQL syntax.
3. Restrict the `authors` field using strict allowlist-based validation for acceptable character sets.
4. Restrict database account permissions to minimal read-only capabilities necessary for search features.
