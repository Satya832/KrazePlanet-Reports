## Title
Integer-based SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://orders.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the place lookup functionality of the application via the `name_to_find` parameter. Due to the lack of parameterized queries, user-supplied search parameters are directly concatenated into backend SQL queries. An unauthenticated attacker can supply crafted SQL commands containing delay functions such as `sleep(10)` to alter the control flow of the database execution. This enables malicious actors to infer database schema structures and systematically extract sensitive information through blind timing attacks.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the map tools portal at `https://orders.pwnedbox.site/index.php`.
2. Locate the "Find Place With Name" search input field (`name_to_find`).
3. Inject the time-delay payload into the `name_to_find` parameter:  
   `new+york1'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`
4. Send the request via Burp Suite Repeater:  
   `GET /index.php?name_to_find=new+york1'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z HTTP/2`
5. Observe that the response delays for over 10 seconds (~10,536 ms), verifying arbitrary SQL command execution.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Location search input field (`name_to_find`) on the web interface.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/44533dd1-e663-4710-ac80-e6c0cc73ee37" />

2. Burp Suite Repeater displaying an HTTP response delay of `10,536 ms` upon executing the injected time payload.

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/9245041a-e12c-40e9-a73e-57289a6eedbe" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to extract arbitrary data from the database using timing inference techniques. This could expose critical application data, database configuration, stored user information, and underlying infrastructure details. Furthermore, depending on the privileges of the database account, the attacker might map internal database architectures or target adjacent databases hosted on the same server, severely degrading data confidentiality and system integrity.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement prepared statements for all dynamic SQL queries processing user-supplied input.
2. Ensure input values from `name_to_find` are never directly interpolated into SQL strings.
3. Enforce strict allowlist-based validation on search terms, restricting unnecessary special characters.
4. Configure the application database account with minimal permissions required for basic search operations.
