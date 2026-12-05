## Title
UNION SQLi - Automattic
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://coupons.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the order reports section of the WooCommerce store via the `coupon_codes` query parameter. Because the application dynamically incorporates user input into backend SQL reporting queries without sufficient parameterization or sanitization, arbitrary SQL commands are executed by the database engine. An attacker can inject conditional delay payloads such as `sleep(10)` to manipulate query flow and cause measurable response delays. This flaw allows external attackers to infer database schemas and systematically exfiltrate sensitive e-commerce store records through blind timing analysis.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Target the WooCommerce reporting endpoint:  
   `https://coupons.pwnedbox.site/index.php?page=wc-reports&tab=orders&report=coupon_usage`
2. Supply the time-delay payload within the `coupon_codes` query parameter:  
   `1'XOR(94102%2aif(now()%3dsysdate(),sleep(10),0))XOR'Z`
3. Dispatch the `GET` request using Burp Suite Repeater.
4. Observe that the server delays the response for approximately 10,590 ms (~10 seconds) before returning a `200 OK` response, confirming SQL execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater displaying an execution delay of `10,590 ms` when submitting the conditional `sleep(10)` payload in the `coupon_codes` parameter.

<img width="1920" height="1023" alt="1" src="https://github.com/user-attachments/assets/9c30d871-ec3e-4473-8a77-a4d56ec050ee" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to execute blind timing attacks against the backend database, enabling full exfiltration of sensitive e-commerce information. This includes customer orders, personal identifying information, payment metadata, WordPress user credentials, and internal store configurations, resulting in a critical breach of data confidentiality and integrity.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Ensure all dynamic reporting queries utilize parameterized statements (such as `$wpdb->prepare()`) to strictly separate user data from SQL syntax.
2. Enforce strict allowlists or alphanumeric sanitization (`sanitize_text_field`) on the `coupon_codes` parameter before database processing.
3. Never concatenate raw GET parameters directly into WordPress database queries.
4. Configure the application database account with only the necessary permissions required for store reporting features.
