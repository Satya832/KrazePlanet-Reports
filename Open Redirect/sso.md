## Title
Open Redirect - Tumblr
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://sso.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
An open redirect exists in the logout flow at `https://sso.pwnedbox.site/`. The logout link uses the `redirect_to` parameter to specify the destination after the request. A crafted destination containing a backslash and a trusted-looking Tumblr domain redirects the browser to Facebook instead. The demonstrated URL places `www.tumblr.com` after a backslash and an `@` character, while the browser ultimately navigates to `facebook.com`. This allows a link beginning with the application’s domain to send a user to a different external website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://sso.pwnedbox.site/`.
2. Open the browser’s Developer Tools and select the **Network** tab.
3. Inspect the **Log out** link. It uses `action=logout` and a `redirect_to` parameter pointing to the Tumblr dashboard.
4. Click **Log out** and observe the request returning a `302` response before the browser navigates to Tumblr.
5. Enter the following modified URL in the browser:
   ```text
   https://sso.pwnedbox.site/?action=logout&redirect_to=https://facebook.com\@www.tumblr.com
   ```
6. Submit the URL and observe that the browser navigates to a Facebook page at `www.facebook.com/@www.tumblr.com`, rather than remaining on the lab domain or navigating to Tumblr.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the lab dashboard.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/4dce62ce-7ac5-491e-a785-012939a05ce5" />

2. The second screenshot shows the logout link and its `redirect_to` parameter.

<img width="1920" height="971" alt="2" src="https://github.com/user-attachments/assets/1c6ca88b-8553-4e3a-97cc-3b82908aa625" />

3. The third screenshot shows the logout request returning a `302` response.

<img width="1920" height="976" alt="3" src="https://github.com/user-attachments/assets/eebef641-1a36-4008-b283-6799d86b60eb" />

4. The fourth screenshot shows the crafted redirect URL in the browser.

<img width="1920" height="968" alt="4" src="https://github.com/user-attachments/assets/eb660566-ac6a-41b5-b6e8-f85d97d7d2d3" />

5. The fifth screenshot shows the resulting Facebook page.

<img width="1920" height="970" alt="5" src="https://github.com/user-attachments/assets/657bea21-56ee-4b80-8e8e-2e01f53f5d3e" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can create a link on the application’s domain that redirects users to an external destination. Such a link could be used in phishing: its initial domain may appear trustworthy even though the user is sent elsewhere. The demonstrated destination is Facebook; the redirect behavior could mislead users about where a link will take them.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Avoid using user-supplied URLs directly as logout redirect destinations.
2. Prefer server-side identifiers mapped to approved destinations.
3. Parse and normalize redirect URLs before validation, then compare the resulting scheme and hostname against a strict allowlist.
4. Reject URLs containing ambiguous characters or destinations that do not match the approved hosts.
5. Add tests for backslashes, user-info syntax and other URL parsing variations.
