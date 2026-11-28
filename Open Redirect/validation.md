## Title
Open Redirect login account
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://validation.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application accepts a user-controlled value in the `redir` parameter. A crafted value containing a protocol-relative URL can direct the browser to an external website after the user signs in. In the demonstrated flow, the user opens a link on the legitimate lab domain and is presented with the normal sign-in page. After submitting valid credentials, the browser is redirected to `evil.com` instead of remaining on the application.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://validation.pwnedbox.site/`.
2. Create an account using the registration form, providing a full name, email address, and password.
3. Open the following crafted URL in the browser:

   ```text
   https://validation.pwnedbox.site/?redir=llink?url=//evil.com
   ```

4. Verify that the application displays the sign-in page with the crafted URL in the address bar.
5. Enter the email address and password for the account created earlier.
6. Click **Sign In**.
7. Observe that the browser navigates to `evil.com` after authentication.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the test account registration form.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/a767b7c8-5e4b-472c-8e94-bf6a81efc4de" />

2. The second screenshot shows the crafted URL and the sign-in page.

<img width="1920" height="969" alt="2" src="https://github.com/user-attachments/assets/b51be6fc-a694-48a9-9e90-7a55e3658f15" />

3. The third screenshot shows the test credentials entered before sign-in.

<img width="1920" height="970" alt="3" src="https://github.com/user-attachments/assets/eb730e72-b08a-4efe-bb58-acaeae5d02d0" />

4. The fourth screenshot shows the browser redirected to `evil.com`.

<img width="1920" height="966" alt="4" src="https://github.com/user-attachments/assets/7fa3509b-2422-4c69-a928-fc7c6fd2fa3b" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can send a user a link that begins with the trusted application domain but redirects to an external website after sign-in. This can support phishing by making the initial link appear legitimate and directing the user to a site that impersonates a trusted service or requests sensitive information.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Use predefined server-side destinations instead of accepting arbitrary redirect URLs.
2. Validate redirect destinations against an allowlist of approved internal paths or exact trusted hosts.
3. Reject protocol-relative destinations beginning with `//`.
4. Validate nested redirect values before navigating.
5. Redirect invalid values to a safe default page.
