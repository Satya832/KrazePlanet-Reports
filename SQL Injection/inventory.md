## Title
Time-based Blind SQL Injection
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://inventory.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability was identified in the student examination result search feature via the `roll_no` parameter. The application fails to properly sanitize user-supplied input before concatenating it directly into SQL queries executed against the backend database. An unauthenticated attacker can inject conditional delay payloads (such as `sleep(10)`) to force the database engine to pause execution. This flaw enables attackers to reconstruct backend tables and systematically exfiltrate sensitive student records through blind inference.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the examination results portal at `https://inventory.pwnedbox.site/index.php`.
2. Populate the required search fields or submit the form to generate the result query.
3. Inject the time-delay payload into the `roll_no` parameter:  
   `123456781'XOR(94102*if(now()=sysdate(),sleep(10),0))XOR'Z`
4. Send the `GET` request using Burp Suite Repeater.
5. Observe that the server delays its response by approximately 10,220 ms, confirming successful SQL code execution.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Examination results search form on the student portal.

<img width="1920" height="968" alt="1" src="https://github.com/user-attachments/assets/6ca311f9-5e75-484f-a417-0783d907d94a" />

2. Burp Suite Repeater displaying an HTTP response delay of `10,220 ms` via the `roll_no` parameter.

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/965ac9a1-a478-47b0-8f7d-531977c3f28a" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated attacker can exploit this vulnerability to perform blind data extraction against the backend database, compromising sensitive student personally identifiable information (PII), academic records, and internal system data. Under certain database configurations, this access can be leveraged to map internal schemas or compromise other databases on the server, resulting in a critical loss of data confidentiality.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries (prepared statements) for all database queries interacting with user input.
2. Validate that the `roll_no` parameter contains only strictly expected numeric/integer values before query execution.
3. Ensure application queries are never constructed using direct variable concatenation.
4. Ensure the database user account possesses only the minimum read privileges required to display result data.
