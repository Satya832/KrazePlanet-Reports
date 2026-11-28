## Title
Open Redirect on Affirm
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://affirm.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists at `https://affirm.pwnedbox.site/`. A crafted URL with a double-slash path followed by an external domain sends the browser to that domain. In the demonstrated example, the initial URL begins with the lab’s domain and contains `//evil.com` in its path. After navigation, the browser loads `evil.com` while retaining the supplied query string. An attacker can use this behavior to create a link that appears to point to the application but leads to an external website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://affirm.pwnedbox.site/`.
2. Locate the **Newsroom** link in the navigation bar.
3. Enter the following crafted URL in the browser:
   ```text
   https://affirm.pwnedbox.site//evil.com?category=all&page=1
   ```
4. Submit the URL.
5. Observe that the browser navigates to `evil.com` with the `category=all&page=1` query string.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the lab page and the **Newsroom** link.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/fb3490a7-6baa-4250-9a36-ea18666ecedb" />

2. The second screenshot shows the crafted URL with `//evil.com` in the path.

<img width="1920" height="961" alt="2" src="https://github.com/user-attachments/assets/fb74fe20-a713-4fad-84a0-86b408f557a4" />

3. The third screenshot shows the browser on `evil.com` with the query string preserved.

<img width="1920" height="969" alt="3" src="https://github.com/user-attachments/assets/1e667602-bcd6-4f5d-978a-5f1c557a2409" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can distribute a link that starts with the application’s domain but redirects users to an external website. This can facilitate phishing by making the initial link appear more trustworthy. An external destination could display misleading content and attempt to persuade users to disclose information or perform unwanted actions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid using untrusted request paths directly as redirect destinations.
2. Reject or safely normalize paths beginning with `//`, which can be interpreted as protocol-relative URLs.
3. Use fixed destinations or validate redirect targets against a strict allowlist.
4. Test redirect handling with double slashes, encoded characters and query strings to ensure redirects intended to be local cannot lead to external domains.
