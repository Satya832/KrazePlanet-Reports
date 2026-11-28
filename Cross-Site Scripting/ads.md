## Title
Stored XSS - Twitter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://ads.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A stored cross-site scripting (XSS) vulnerability exists in the **Report Name** field. JavaScript submitted as part of a report name executes when the saved report is displayed in the network reports list.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://ads.pwnedbox.site/ and create an account.
2. Sign in and click **New Network Report**.
3. Enter the following payload in the **Report Name** field:

   ```html
   s@t><img src=x onerror=alert("Rname")>
   ```

4. Select an ad network and date range, and enter estimated impressions and clicks.
5. Click **Run & Save Report**.
6. Observe the `Rname` alert when the saved report appears in the list.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Account registration form on the lab website.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/1ae5fa61-4d20-4d97-a138-fcc150a8cb01" />

2. Signed-in network reports page with the **New Network Report** button.

<img width="1919" height="968" alt="2" src="https://github.com/user-attachments/assets/aff3b64f-ef8e-44ec-9460-4290d9b5b060" />

3. Payload entered in the report name field.

<img width="1920" height="968" alt="3" src="https://github.com/user-attachments/assets/4df05374-d2a4-4e9e-905b-5c2c76957839" />

4. JavaScript alert displayed after the report is saved.

<img width="1920" height="969" alt="4" src="https://github.com/user-attachments/assets/a4b59d22-e062-4636-9425-5dc2b64b7aaa" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can create a report containing JavaScript that executes in the browser of an authenticated user viewing the network reports page.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Apply context-aware output encoding to report names before displaying them.
2. Render report names as text rather than HTML.
3. Implement a restrictive Content Security Policy as an additional layer of protection.
