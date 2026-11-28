## Title
Open redirect using checkout_url
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://myshopify.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The login flow at `https://myshopify.pwnedbox.site/account/login` can redirect a user to an external website through a configured URL redirect. In the demonstrated flow, the `checkout_url` parameter contains `https://checkout.shopify.com/satya`, while the store’s URL redirects list maps `/satya` to `https://evil.com`. After signing in using the crafted login URL, the browser navigates to `evil.com`. The proof of concept also shows a newly registered account accessing the URL redirects administration page. This combination allows a redirect destination to be associated with a path used in the login flow.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit `https://myshopify.pwnedbox.site/` and create an account.
2. Select **Admin** and sign in with the newly created account.
3. Open **Navigation** and locate the **URL redirects** page.
4. Configure or verify a redirect with the following values:
   ```text
   Old path: /satya
   Redirect to: https://evil.com
   ```
5. Open the following login URL:
   ```text
   https://myshopify.pwnedbox.site/account/login?checkout_url=https://checkout.shopify.com/satya
   ```
6. Enter the account credentials and select **Sign in**.
7. Observe that the browser navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the account registration form.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/6fc1505e-f241-4a72-9d4f-ff8febfa2314" />

2. The second screenshot shows sign-in with `/admin` as the checkout destination.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/072452fd-3948-4290-943b-c642d5283a4b" />

3. The third screenshot shows the `/satya` redirect configured to point to `evil.com`.

<img width="1920" height="966" alt="3" src="https://github.com/user-attachments/assets/df29ba34-dbdb-43f1-8919-18cc6352488a" />

4. The fourth screenshot shows the login URL containing the crafted checkout destination.

<img width="1920" height="968" alt="4" src="https://github.com/user-attachments/assets/28bcaa4a-5b50-40e6-b5ad-fe86d8ff6620" />

5. The fifth screenshot shows the account credentials entered before sign-in.

<img width="1920" height="966" alt="5" src="https://github.com/user-attachments/assets/dcd5f5ba-b6e4-488b-850a-edae0b845283" />

6. The sixth screenshot shows the browser on `evil.com` after sign-in.

<img width="1920" height="968" alt="6" src="https://github.com/user-attachments/assets/629ac2ba-b060-416d-9a14-68e4ec5524a5" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A crafted login link can send a user to an external website after authentication. An attacker could use the trusted application domain in the initial link to make it appear legitimate, then direct the user to a misleading page for phishing. Access to redirect configuration by a newly registered account also permits an untrusted user to influence redirect destinations.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Restrict access to redirect administration and modification to authorized administrators.
2. Validate checkout destinations against an exact allowlist of approved hosts and paths.
3. Ensure approved checkout URLs cannot resolve through store-managed redirects to unapproved external destinations.
4. Reject or safely handle redirect chains that lead outside the approved destinations.
5. Review existing redirect rules for unauthorized or unexpected external URLs.
