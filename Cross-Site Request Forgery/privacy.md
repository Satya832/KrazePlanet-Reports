## Title
CSRF Account Wipe - Irreversible Data Deletion
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://privacy.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The account deletion endpoint at `https://privacy.pwnedbox.site/index.php?action=delete` is vulnerable to Cross-Site Request Forgery (CSRF). The deletion request is a POST with an empty body and no CSRF token. An attacker can create a page that automatically submits this request from a victim’s browser. If the victim is signed in and the browser includes their session cookie, the application can process the deletion without the victim intentionally selecting the option.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://privacy.pwnedbox.site/index.php`.
2. Sign in with the provided test account:
   - Email: `james@shopzone.com`
   - Password: `james@123`
3. Open **My Account** and locate the **Delete My Account & Data** button.
4. Using a test account, capture the deletion request in Burp Suite. The request is a POST to `/index.php?action=delete` with an empty body.
5. Generate a CSRF proof of concept from the captured request. The following form automatically submits a deletion request:

   ```html
   <html>
   <body>
     <form action="https://privacy.pwnedbox.site/index.php?action=delete" method="POST">
       <input type="submit" value="Submit request">
     </form>
     <script>
       document.forms[0].submit();
     </script>
   </body>
   </html>
   ```

6. While signed in as the test user, use Burp Suite’s **Test in browser** option to open the generated proof of concept in the authenticated browser.
7. Observe that the browser returns to the sign-in page and displays: “Your account and all associated data have been permanently deleted.”

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Sign-in page showing the James test account.

<img width="1920" height="962" alt="1" src="https://github.com/user-attachments/assets/2f5ff9a3-07f1-444a-b4d6-961a4a576907" />

2. Account page with the account deletion option.

<img width="1920" height="966" alt="2" src="https://github.com/user-attachments/assets/3f5363e5-5805-442e-a01c-be759edc13a3" />

3. Captured deletion request and generated CSRF form in Burp Suite.

<img width="1920" height="1025" alt="3" src="https://github.com/user-attachments/assets/2ac56514-b380-4712-bf16-7df1c9123e50" />

4. Sign-in page displaying the account deletion confirmation.

<img width="1920" height="966" alt="4" src="https://github.com/user-attachments/assets/c2fc0325-2b54-4086-a438-5d11141291b5" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker could cause a signed-in user’s account to be deleted without their consent. The deletion can remove the user’s order history, saved addresses, and account data, preventing access to the account and causing permanent data loss.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Require a unique, session-bound CSRF token for account deletion and validate it server-side.
2. Validate the `Origin` or `Referer` header as an additional defense against cross-origin requests.
3. Configure session cookies with appropriate `SameSite`, `Secure`, and `HttpOnly` attributes.
4. Require recent authentication and explicit confirmation before deleting an account.
