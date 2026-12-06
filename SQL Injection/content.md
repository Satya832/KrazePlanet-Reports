## Title
ORDER BY SQLi - Grab
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://content.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A security vulnerability was identified in the Formidable Forms preview functionality at `https://content.pwnedbox.site/`. The application improperly parses and executes WordPress shortcodes passed directly through user-controlled POST parameters such as `after_html` within the `frm_forms_preview` action. By supplying crafted shortcode directives like `[display-frm-data]` with modified `id` or `order_by` attributes, untrusted input is evaluated directly by backend database querying routines. Consequently, an attacker can bypass access controls to query arbitrary form records and inject dynamic SQL logic to exfiltrate restricted data.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the form management dashboard at `https://content.pwnedbox.site/`.
2. Click the "Preview Entries" button to trigger the preview generation routine.
3. Intercept the resulting HTTP POST request directed to `/index.php` in a proxy tool.
4. Locate the `after_html` parameter and inject a modified shortcode payload (e.g., `XXX[display-frm-data id=2 order_by=id limit=3 order=id]YYY`).
5. Forward the request and observe the server response returning unauthorized form submission records and customer data.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Initial Formidable Pro form interface with the "Preview Entries" feature:  

<img width="1920" height="964" alt="1" src="https://github.com/user-attachments/assets/fb59b7e3-1a92-4364-b6d0-7a65550386fb" />

2. Form preview loaded displaying default driver partner submissions for `form_id=1`:  

<img width="1920" height="963" alt="2" src="https://github.com/user-attachments/assets/36287532-0509-4aa9-9b4e-e0ac6e783c50" />

3. Intercepted HTTP POST request containing shortcode attributes within the `after_html` parameter:  

<img width="1920" height="1019" alt="3" src="https://github.com/user-attachments/assets/b397e38d-f7fa-4c71-9d9c-07a0e1407558" />

4. Server response confirming arbitrary data extraction (`form_id=2`) via shortcode parameter injection:

<img width="1920" height="1022" alt="4" src="https://github.com/user-attachments/assets/76fa016e-a58f-4474-a62a-be67827e8993" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to execute arbitrary shortcodes and manipulate dynamic database queries without proper authorization. This enables unauthorized users to retrieve restricted form records, private personal data (such as names, emails, phone numbers, and vehicle details), and internal registration logs across any form identifier. Furthermore, manipulating shortcode query attributes allows attackers to perform SQL injection attacks to compromise the entire underlying database.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Sanitize and strip executable WordPress shortcodes from user-supplied parameters such as `after_html` prior to rendering.
2. Implement strict server-side authorization checks to ensure the requesting user has permission to access the target form data.
3. Enforce parameterized queries (prepared statements) across all dynamic query-building routines handled by shortcode handlers.
4. Update the Formidable Forms plugin to the latest vendor-supported version.
