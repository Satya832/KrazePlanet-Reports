## Title
Open Redirect - Omise
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://links.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists at `https://links.pwnedbox.site/`. A path beginning with `//` followed by an external domain causes the browser to navigate to that domain. An attacker can craft a link using the application’s domain to redirect a user to an external site.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Open the lab at `https://links.pwnedbox.site/`.
2. Enter the following URL in the browser:
   ```text
   https://links.pwnedbox.site//evil.com
   ```
3. Observe that the browser navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the application’s blog page.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/0b1ac488-afe6-4145-a005-081a643256cf" />

2. The second screenshot shows the crafted URL in the browser’s address bar.

<img width="1920" height="971" alt="2" src="https://github.com/user-attachments/assets/77886618-0239-4e93-a643-83d1f88d9d9d" />

3. The third screenshot shows the browser on `evil.com` after redirection.

<img width="1920" height="967" alt="3" src="https://github.com/user-attachments/assets/7defbe3c-7e07-495d-9b25-5f32696ddea7" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can distribute a link that begins with the application’s domain but redirects users to an external site. This could be used to make phishing links appear more trustworthy.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Do not use untrusted request paths directly as redirect destinations.
2. Reject paths beginning with `//` when constructing local redirects.
3. Use predefined redirect destinations or validate destinations against a strict allowlist.
