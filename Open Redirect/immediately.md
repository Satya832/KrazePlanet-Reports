## Title
Open Redirect via "next" parameter in third-party authentication
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://immediately.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application uses the `next` parameter to determine where a user is sent after signing in. A crafted value beginning with multiple slashes can cause the browser to navigate to an external domain. In the demonstrated flow, the crafted link displays the normal sign-in form on the lab domain. After the user submits credentials, the browser is redirected to `evil.com` instead of an internal application page.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://immediately.pwnedbox.site/` and obtain a test account.
2. Locate the **Sign in to start translating** link. Its normal URL uses the `next` parameter to specify the dashboard as the destination.
3. Open the following crafted URL in the browser:

   ```text
   https://immediately.pwnedbox.site/accounts/login/?next=///evil.com
   ```

4. Verify that the application displays the sign-in form while the crafted `next` value remains in the address bar.
5. Enter the test account’s username and password.
6. Click **Sign in**.
7. Observe that the browser navigates to `evil.com` after sign-in.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the home page and the sign-in link with its normal dashboard destination.

<img width="1920" height="968" alt="1" src="https://github.com/user-attachments/assets/9281f8d0-78c6-4cf3-b7bb-fa062887cf61" />

2. The second screenshot shows the sign-in page opened with the crafted `next` value.

<img width="1920" height="977" alt="2" src="https://github.com/user-attachments/assets/e2d4939f-e69f-46e9-bd30-7e27d34c44ae" />

3. The third screenshot shows the test credentials entered in the sign-in form.

<img width="1920" height="974" alt="3" src="https://github.com/user-attachments/assets/92bec061-6f03-4e6c-83f5-5840a58f2e21" />

4. The fourth screenshot shows the browser on the external `evil.com` page.

<img width="1920" height="967" alt="4" src="https://github.com/user-attachments/assets/9b535c47-5c1d-45bf-8b70-acc95c0401d1" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can share a link that begins with the trusted application domain but sends the user to an external website after sign-in. This can make a phishing link appear more credible and lead the user to a page that impersonates a legitimate service or requests sensitive information.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Use predefined server-side destinations for post-login redirects instead of arbitrary user-supplied URLs.
2. Validate the `next` value as an approved internal path before using it.
3. Reject protocol-relative URLs and paths beginning with multiple slashes.
4. Normalize and validate encoded or alternate URL formats before redirecting.
5. Send users to a safe default page when the supplied destination is invalid.
