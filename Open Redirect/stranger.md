## Title
Open Redirect on HackerOne
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://stranger.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists at `https://stranger.pwnedbox.site/`. A crafted path containing multiple leading slashes and an external domain causes the browser to navigate away from the application to that domain. The proof of concept demonstrates redirection to `evil.com` using both a multiple-slash path and a variation with a URL-encoded dot. A link can therefore begin with the application’s domain while ultimately sending the user to an external website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://stranger.pwnedbox.site/` and confirm that the HackerOne-style home page loads.
2. Enter the following crafted URL in the browser:
   ```text
   https://stranger.pwnedbox.site///evil.com/
   ```
3. Submit the URL and observe that the browser navigates to `evil.com`.
4. Return to the lab and test the URL-encoded variation:
   ```text
   https://stranger.pwnedbox.site//evil%2Ecom
   ```
5. Submit the second URL and observe that the browser again navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the lab home page.

<img width="1920" height="968" alt="1" src="https://github.com/user-attachments/assets/97f67713-7ad6-42d3-b188-9a9f997b4115" />

2. The second screenshot shows the crafted multiple-slash URL.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/43100440-d33a-411a-bfc4-45fc32a71aff" />

3. The third screenshot shows the browser on `evil.com` after the first redirect.

<img width="1920" height="970" alt="3" src="https://github.com/user-attachments/assets/ccc72fba-6770-439a-a9f9-902cb257385c" />

4. The fourth screenshot shows the URL-encoded destination variation.

<img width="1918" height="969" alt="4" src="https://github.com/user-attachments/assets/4f80d656-4177-4cf5-b4ac-b74052c2b937" />

5. The fifth screenshot shows the browser on `evil.com` after the second redirect.

<img width="1920" height="970" alt="5" src="https://github.com/user-attachments/assets/4470c4d5-a041-46f0-b7a7-fde364eb5b2b" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can share a link that begins with the application’s domain but redirects users to an external website. This can facilitate phishing by making the initial link appear more trustworthy. The external destination could present misleading content and ask users to disclose information or perform unwanted actions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid using untrusted request paths directly as redirect destinations.
2. Reject or safely normalize paths with multiple leading slashes before constructing redirects.
3. Validate destinations after URL decoding and normalization, using a strict allowlist where external redirects are required.
4. Test redirect handling with encoded characters and multiple-slash paths to ensure local redirects cannot lead to unapproved domains.
