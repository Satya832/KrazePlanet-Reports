## Title
Open Redirect - Omise
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://links.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists at `https://links.pwnedbox.site/`. When a user visits a path beginning with two slashes followed by an external domain, the application redirects the browser to that domain. For example, the path `//evil.com` is interpreted as a protocol-relative destination. Although the crafted link begins with the application’s domain, the browser ultimately navigates to `evil.com`. This allows an attacker to use the trusted domain as the starting point of a link leading to an external website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Open the lab application at:
   ```text
   https://links.pwnedbox.site/
   ```
2. Confirm that the application displays the Omise Developer Blog.
3. Append a double slash and an external domain to the application URL. For this proof of concept, enter:
   ```text
   https://links.pwnedbox.site//evil.com
   ```
4. Submit the URL in the browser.
5. Observe that the browser navigates away from the application and loads `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the Omise Developer Blog at the lab domain.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/544a9aed-f8be-4a96-8096-bebbe87e39df" />

2. The second screenshot shows the crafted double-slash URL entered in the address bar.

<img width="1920" height="971" alt="2" src="https://github.com/user-attachments/assets/bf85b903-3e0c-48eb-90e2-9242aaa9ada3" />

3. The third screenshot shows the external `evil.com` page loaded after the redirect.

<img width="1920" height="967" alt="3" src="https://github.com/user-attachments/assets/a6422e11-90e1-4840-80b7-c30532a0b316" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can create a link that starts with the application’s legitimate domain but sends users to an external website. This can make a phishing link appear more trustworthy before it is opened. The destination could present a misleading page designed to persuade users to disclose information or perform unwanted actions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid using untrusted request paths directly as redirect destinations.
2. Reject or safely handle paths beginning with `//`, as browsers can interpret them as protocol-relative external URLs.
3. Use predefined destinations or validate redirect destinations against a strict allowlist.
4. Test redirect handling with double slashes and other URL variations to ensure local redirects cannot lead to external domains.
