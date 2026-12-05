## Title
Boolean-Blind SQLi - Zomato
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://rest.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the partner onboarding API handler via the sales lead identifier path parameter. The application dynamically incorporates the route identifier into backend database queries without adequate parameterization or UUID syntax validation. An attacker can inject conditional delay payloads (such as `sleep(10)`) within the sales lead identifier segment to manipulate query execution. This vulnerability allows an external attacker to force server execution delays and systematically extract sensitive database records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the outlet registration portal at `https://rest.pwnedbox.site/`.
2. Populate the registration form fields and submit the request.
3. Capture the outgoing `PUT /index.php?api/consumer/onboarding/saleslead/<UUID>` request using Burp Suite.
4. Append the time-delay payload directly to the UUID in the URL path:  
   `1df20c23-baf6-4b4f-8a06-eb0141fbf288%22XOR(if(now()%3dsysdate(),sleep(10),0))XOR%22Z`
5. Send the request and observe the server pausing execution, returning a `200 OK` response after approximately 10,599 ms (~10 seconds).
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Web registration form interface hanging in a "Submitting..." state during payload execution.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/1ac7ae20-2684-4d4d-a7bc-2f4fb12da0e5" />

2. Burp Suite Repeater confirming the time-based SQL injection with an execution latency of 10,599 ms.

<img width="1920" height="1019" alt="2" src="https://github.com/user-attachments/assets/1bad54df-8d32-415b-bb01-c6c8779eee2f" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to perform automated blind data exfiltration against the backend database engine. This exposes sensitive merchant onboarding details, customer phone numbers, internal sales lead identifiers, and database administrative credentials. The compromise of this database layer severely undermines system confidentiality and can provide a foothold for unauthorized data tampering or lateral movement across internal services.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce parameterized queries (prepared statements) for all database operations handling route identifiers and sales lead lookups.
2. Validate that the sales lead identifier matches a strict standard UUID regex format (e.g., `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`) before processing backend logic.
3. Never concatenate unvalidated URL path segments directly into SQL command strings.
4. Restrict database account permissions to the minimum necessary access required for consumer onboarding records.
