## Title
Time-based Blind SQLi - Zomato
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://menu.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Time-Based Blind SQL Injection vulnerability exists in the restaurant management dashboard via the `item_id` POST parameter when handling the `add_menu_item_tags` method. Because user input is concatenated directly into backend database queries without proper parameterization or type validation, untrusted input is evaluated directly by the database engine. An attacker can supply conditional delay payloads (such as `sleep(10)`) to force the database to pause execution. This vulnerability allows attackers to infer database schema details and exfiltrate sensitive application data through systematic blind timing inference.
## Steps to Reproduce
1. Intercept or construct a `POST` request to `https://menu.pwnedbox.site/index.php` using Burp Suite.
2. Ensure the request headers specify `Content-Type: application/x-www-form-urlencoded`.
3. Set the POST body containing the time-delay payload inside the `item_id` parameter:  
   `method=add_menu_item_tags&res_id=1111&menu_id=10&item_id=if(now()%3dsysdate(),sleep(10),0)&new_tags%5B%5D=bestseller`
4. Send the request and observe that the response is delayed by approximately 10,949 ms (~11 seconds), confirming arbitrary SQL execution.ear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Burp Suite Repeater showing the `item_id` parameter injected with a `sleep(10)` function, resulting in a server response delay of 10,949 ms.

<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/78a60563-a9f2-4b8c-a11e-2139416fbdcd" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to perform blind timing-based data extraction against the underlying database. This exposes sensitive operational data, restaurant configurations, user information, and administrative credentials, leading to a complete compromise of database confidentiality and data integrity.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement parameterized queries for all database updates and lookups handling the `item_id` parameter.
2. Enforce server-side integer casting or validation on the `item_id` parameter before incorporating it into application logic.
3. Ensure no raw input from form bodies is dynamically concatenated into backend SQL commands.
4. Restrict the database account's permissions to only the essential tables and operations required by the menu management function.
