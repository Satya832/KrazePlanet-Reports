## Title
Open Redirect - Semrush
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://out.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists at `https://out.pwnedbox.site/` through the `url` query parameter. The application uses this parameter to redirect users when they select a **Visit Page** link. By changing its value to an external domain, a user can be redirected to a destination different from the original source page. An attacker could construct a link that begins with the lab’s domain but sends the recipient to an external website. The demonstrated destination is `evil.com`.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://out.pwnedbox.site/`.
2. Locate a **Visit Page** button in the Organic Keyword Rankings table. The link points to the lab domain and includes the destination in the `url` parameter.
3. Open the browser’s Developer Tools and select the **Network** tab.
4. Click the button and inspect the request to the lab domain. The request returns `302 Found` and redirects the browser to the corresponding Semrush page.
5. Replace the original destination with `https://evil.com` by entering the following URL:
   ```text
   https://out.pwnedbox.site/?url=https://evil.com
   ```
6. Submit the URL and observe that the browser navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows a **Visit Page** link and its redirect URL.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/85204a8e-7fe3-46cb-9605-162f4263393b" />

2. The second screenshot shows the original redirect request returning `302 Found` and loading the Semrush features page.

<img width="1920" height="970" alt="2" src="https://github.com/user-attachments/assets/5d3cc718-a25e-4c90-b519-f3f2979c7135" />

3. The third screenshot shows the modified URL containing `evil.com` as the destination.

<img width="1920" height="969" alt="3" src="https://github.com/user-attachments/assets/7a8c7521-aa3c-4b09-b113-a46562672d44" />

4. The fourth screenshot shows the browser on `evil.com` after redirection.

<img width="1920" height="966" alt="4" src="https://github.com/user-attachments/assets/8487a1f7-ca3c-435d-8c49-4684e2213e9f" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can share a link that appears to start at the application’s domain but redirects users to an external website. This can facilitate phishing by making the initial link appear more trustworthy. A malicious destination could then attempt to persuade users to disclose information or perform unwanted actions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid accepting arbitrary destinations directly from the `url` parameter.
2. Use server-side identifiers mapped to approved destination URLs where possible.
3. If external redirects are required, parse the destination and validate its scheme and hostname against a strict allowlist.
4. Reject malformed or unapproved destinations rather than redirecting to them.
