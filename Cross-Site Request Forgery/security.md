## Title
CSRF Password Change - Unprotected Account Settings
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://security.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The password change request accepts `new_password` and `confirm_password` values without a CSRF token or the current password in the demonstrated request. A cross-site HTML form can submit these values using an authenticated user’s browser session. In the test, the form set the test account’s password to `123456`. The application displayed a successful password update message, and a subsequent attempt to use the original test credentials returned an invalid credentials error.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit `https://security.pwnedbox.site/` and sign in to the Ryan test account using the credentials displayed on the lab sign-in page.
2. While the test account remains signed in, create the following HTML file or use Burp Suite’s CSRF PoC generator:

   ```html
   <html>
   <body>
     <form action="https://security.pwnedbox.site/index.php?action=settings" method="POST">
       <input type="hidden" name="new_password" value="123456">
       <input type="hidden" name="confirm_password" value="123456">
     </form>
     <script>
       document.forms[0].submit();
     </script>
   </body>
   </html>
   ```

3. Open the PoC from a separate origin in the same browser session, or use **Test in browser** in Burp Suite.
4. Observe that the form automatically submits the password change request.
5. Confirm that the settings page displays **Your password has been updated successfully**.
6. Sign out and attempt to sign in with the original Ryan test credentials. The application returns an invalid email or password message.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the Ryan test account being used to sign in.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/ca3b6873-685a-4f4a-bc85-f09ac7742f9c" />

2. The second screenshot shows the generated CSRF form and password change request.

<img width="1920" height="1019" alt="2" src="https://github.com/user-attachments/assets/e7958df4-b3fb-4895-9df3-27ea4c53aa58" />

3. The third screenshot shows the successful password update message.

<img width="1920" height="965" alt="3" src="https://github.com/user-attachments/assets/c688837c-ccbc-4444-9cfc-372ff7af8340" />

4. The fourth screenshot shows the original test credentials being rejected after the update.

<img width="1920" height="966" alt="4" src="https://github.com/user-attachments/assets/81dadb4a-5dfb-4b81-8a75-7e24ce49151f" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can cause a signed-in user’s browser to submit an unwanted password change by directing the user to a malicious page. Setting the password to an attacker-chosen value can lock the user out and potentially give the attacker access to the account.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Require and validate an unpredictable, session-bound CSRF token on password change requests.
2. Require the current password or recent reauthentication before changing a password.
3. Validate the `Origin` header and, where appropriate, the `Referer` header for state-changing requests.
4. Set session cookies with `Secure`, `HttpOnly`, and an appropriate `SameSite` policy as defense in depth.
