## Title
Stored XSS - Forum Discussions (Reddit Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://community.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The discussion comment functionality renders submitted HTML, allowing an image error handler to execute JavaScript. The proof of concept shows a `Discussion` alert after the comment is submitted. A payload was also entered in the registration **Affiliation / Bio** field, but the screenshots do not demonstrate its execution.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://community.pwnedbox.site/index.php?view=register and register a test account.
2. Sign in at https://community.pwnedbox.site/index.php?view=login.
3. Open the discussion at https://community.pwnedbox.site/index.php?active_post=1.
4. Enter the following payload in the **Join the discussion** field:
   ```html
   s@t<img src=x onerror=alert("Discussion")>
   ```
5. Click **Comment**.
6. Observe the alert displaying `Discussion` when the comment is rendered.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the registration form with a test payload in the bio field.

<img width="1920" height="974" alt="1" src="https://github.com/user-attachments/assets/a35e6100-f915-4b0a-bce1-2e1b3e30025f" />

2. The second screenshot shows the test account sign-in form.

<img width="1920" height="973" alt="2" src="https://github.com/user-attachments/assets/1b238609-40da-4806-b5fe-835768c66657" />

3. The third screenshot shows the payload entered in the discussion comment field.

<img width="1918" height="972" alt="3" src="https://github.com/user-attachments/assets/504c0b9a-4dab-4815-bd04-60bc9bc27976" />

4. The fourth screenshot shows the `Discussion` alert after the comment is submitted.

<img width="1918" height="970" alt="4" src="https://github.com/user-attachments/assets/f78a8b51-f44a-4bc0-b792-a42a5f6c5617" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker could submit a malicious comment that executes JavaScript when rendered. If other users view the affected discussion, the script could perform actions or access data available to their sessions. Execution in another user's browser is not shown in the screenshots.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Encode comment content before rendering it as HTML.
2. If HTML formatting is required, sanitize comments using a trusted allowlist-based HTML sanitizer.
3. Remove event-handler attributes such as `onerror` and disallow unsafe URL schemes.
4. Apply appropriate output encoding to profile fields, including **Affiliation / Bio**.
5. Implement a restrictive Content Security Policy as defense in depth.
