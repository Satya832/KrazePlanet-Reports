## Title
Open Redirect - Omise
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://links.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application at `https://links.pwnedbox.site/` redirects users to an external domain when it is supplied in a double-slash path. An attacker can craft a link using the application’s domain that redirects users to an attacker-selected website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://links.pwnedbox.site/`.
2. Enter the following URL in the browser:
   ```text
   https://links.pwnedbox.site//evil.com
   ```
3. Observe that the browser is redirected to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the application’s blog page.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/580c67a8-7ff8-4951-bead-55d7c2fbdf6d" />

2. The second screenshot shows the crafted URL containing the double-slash path.

<img width="1920" height="971" alt="2" src="https://github.com/user-attachments/assets/7ef9f142-6d13-4937-a861-0b10b117ae7b" />

3. The third screenshot shows the browser redirected to `evil.com`.

<img width="1920" height="967" alt="3" src="https://github.com/user-attachments/assets/ac4c06ac-0c20-4beb-89bb-3fe706a06403" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can use a link on the application’s domain to redirect users to an external website, potentially facilitating phishing.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Reject or safely normalize paths beginning with double slashes before using them as redirect destinations.
2. Use predefined destinations or validate redirect URLs against a strict allowlist.
3. Ensure redirects intended for local paths cannot be interpreted as external URLs.
