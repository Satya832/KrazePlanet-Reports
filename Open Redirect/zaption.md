## Title
Open redirect filter bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://zaption.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists in the logout flow at `https://zaption.pwnedbox.site/logout`. The **Sign out** link uses the `returnTo` parameter to specify where the browser should navigate after logout. The parameter accepts a protocol-relative destination beginning with `//`. When `//evil.com` is supplied, the browser navigates to `evil.com` rather than returning to a page on the lab domain. An attacker can craft a link that begins with the application’s domain but directs a user to an external website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://zaption.pwnedbox.site/` and create an account.
2. Open the account menu and locate **Sign out**. The link uses `/logout` with `returnTo=/`.
3. Open the browser’s Developer Tools, select the **Network** tab and click **Sign out**.
4. Inspect the logout request and observe its `302 Found` response.
5. Replace the `returnTo` value with a protocol-relative external destination and visit:
   ```text
   https://zaption.pwnedbox.site/logout?returnTo=//evil.com
   ```
6. Observe that the browser navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the account registration form.

<img width="1920" height="965" alt="1" src="https://github.com/user-attachments/assets/3e374e58-cf93-4a06-9d50-a1273b4ae7f4" />

2. The second screenshot shows the signed-in account menu and logout link.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/8b14047c-9b61-4954-92a3-1b2c75d7eb5c" />

3. The third screenshot shows the normal logout request returning `302 Found`.

<img width="1920" height="969" alt="3" src="https://github.com/user-attachments/assets/ff8e1ea7-650a-4ae6-9147-49c93eecb073" />

4. The fourth screenshot shows the modified `returnTo` URL.

<img width="1920" height="969" alt="4" src="https://github.com/user-attachments/assets/655bdc64-36c8-4ad0-b9ee-38aac6f1983b" />

5. The fifth screenshot shows the browser on `evil.com` after redirection.

<img width="1920" height="967" alt="5" src="https://github.com/user-attachments/assets/f13ef121-f131-4da6-a83a-ee7beffc4159" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can distribute a link that starts with the application’s domain but sends users to an external website. This can facilitate phishing by making the initial link appear trustworthy. A malicious destination could present misleading content and ask users to disclose information or perform unwanted actions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid using the `returnTo` parameter directly as a redirect destination.
2. Prefer fixed destinations or server-side identifiers mapped to approved pages.
3. If local paths are accepted, reject protocol-relative paths beginning with `//` and other ambiguous URL forms.
4. Parse and validate redirect destinations against a strict allowlist, and fall back to a safe local page when validation fails.
