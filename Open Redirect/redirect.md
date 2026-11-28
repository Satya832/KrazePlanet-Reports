## Title
Basic URL Parameter Redirect
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://redirect.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application at `https://redirect.pwnedbox.site/` redirects users to the destination supplied in the `url` parameter. The parameter accepts an arbitrary external URL, allowing an attacker to create a link that redirects users to an attacker-selected website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://redirect.pwnedbox.site/`.
2. Open the browser's Developer Tools and select the **Network** tab.
3. Click an article's external link and inspect the request to see that its destination is supplied through the `url` parameter.
4. Replace the destination with an external URL and visit:
   ```text
   https://redirect.pwnedbox.site/?url=https://evil.com
   ```
5. Observe that the application responds with `302 Found` and a `Location: https://evil.com` header, redirecting the browser to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The DevPulse page displays links to external articles.

<img width="1920" height="966" alt="1" src="https://github.com/user-attachments/assets/94e037aa-d183-49a7-8e41-c2b57820a082" />

2. The browser's Network tab is opened before clicking an article link.

<img width="1920" height="971" alt="2" src="https://github.com/user-attachments/assets/4b1ed27d-8434-43be-917a-d569a4e3bdca" />

3. The article link generates a redirect request containing the destination in the `url` parameter.

<img width="1920" height="972" alt="3" src="https://github.com/user-attachments/assets/8572e5aa-dbb7-4a7c-b9f4-d15f5a28e580" />

4. A modified request redirects the browser to `evil.com` with a `302 Found` response.

<img width="1920" height="969" alt="4" src="https://github.com/user-attachments/assets/5bf98ddd-ae0e-4a33-8761-3226d766711c" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can use a link on the trusted application domain to redirect users to an external website. This can facilitate phishing by making the initial link appear legitimate.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid accepting arbitrary redirect destinations from user input.
2. Use server-side identifiers mapped to approved destinations, or validate destinations against a strict allowlist of permitted schemes and hosts.
3. Reject unapproved or malformed redirect URLs.
