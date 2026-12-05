## Title
CRUD SQL Injection - Book Management
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://library.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability was identified in the book search mechanism of the application via the `q` parameter. Due to the lack of parameterized queries, user input submitted via the search query is concatenated directly into backend SQL commands. An attacker can supply crafted SQL functions such as `sleep(10)` to manipulate query execution and cause conditional response delays. This allows unauthenticated external users to infer data and systematically extract information from the underlying database.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the application home page at `https://library.pwnedbox.site/`.
2. Locate the search input field in the top navigation header.
3. Submit a search request or send a `GET` request containing the time-delay payload in the `q` parameter:  
   `GET /index.php?q=1'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z HTTP/2`
4. Capture and forward the request using a web proxy like Burp Suite.
5. Observe that the server pauses execution and responds after approximately 10,283 ms, confirming SQL injection.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Search input field identified on the Atlantic Books storefront.

<img width="1920" height="965" alt="1" src="https://github.com/user-attachments/assets/97715d40-9de8-4867-8a0b-edcdb49e3d9a" />

2. Burp Suite Repeater demonstrating the time-based delay with a response duration of 10,283 ms.

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/a02dabaa-4b96-40fb-907a-01521a46211b" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to perform blind inference attacks, enabling the extraction of sensitive database contents such as user credentials, order records, and backend configuration data. Depending on database user privileges, an attacker might also map internal tables or read restricted database schemas, compromising overall confidentiality and data integrity.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all search queries to treat user input strictly as data.
2. Ensure search parameters are never directly concatenated into raw SQL statements.
3. Implement server-side validation to restrict search input to expected alphanumeric characters and search terms.
4. Restrict database account permissions to read-only access for search functions where applicable.
