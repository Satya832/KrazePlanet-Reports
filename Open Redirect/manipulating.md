## Title
Open Redirect Vulnerability in OAuth Flow Leading to Potential Phishing Attack
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://manipulating.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The OAuth authorization flow at `https://manipulating.pwnedbox.site/oauth/authorize` accepts a modified `redirect_uri` value. Changing the callback host from the application domain to an external domain changes the destination displayed on the authorization page. After authorization, the browser navigates to the supplied external domain. The demonstrated request uses `response_type=code`, making strict callback validation important for protecting the authorization flow.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://manipulating.pwnedbox.site/`.
2. Click **Sign in with Lichess** to open the authorization page.
3. Observe that the normal `redirect_uri` points to `https://manipulating.pwnedbox.site/auth/lichess/`.
4. In the authorization URL, replace the `redirect_uri` value with:

   ```text
   https://bing.com/auth/lichess/
   ```

5. Load the modified URL, retaining the other authorization parameters.
6. Confirm that the authorization page now displays `https://bing.com/auth/lichess/` as the redirect destination.
7. Click **Authorize**.
8. Observe that the browser navigates to the external `bing.com` domain.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the lab home page and the sign-in button.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/cc8f96c0-da0e-4d13-bad5-42c80bc83a1a" />

2. The second screenshot shows the authorization page with the original callback destination.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/a95347f1-4873-4b60-b1ce-7adcee54aeb1" />

3. The third screenshot shows the modified callback destination displayed on the authorization page.

<img width="1920" height="970" alt="3" src="https://github.com/user-attachments/assets/c267807e-da88-4b53-a558-ab0197a67c7e" />

4. The fourth screenshot shows the Authorize button and the modified redirect URI in its link.

<img width="1920" height="967" alt="4" src="https://github.com/user-attachments/assets/08ad3991-3d12-45a6-ba9e-0d3fb50e3220" />

5. The fifth screenshot shows the browser on `bing.com` after authorization.

<img width="1920" height="970" alt="5" src="https://github.com/user-attachments/assets/4912d219-ccda-4bff-8caa-b9ec29fee5f3" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can manipulate the authorization link to direct a user to an external website after consent. This can facilitate phishing using a link that initially points to the trusted lab domain. An attacker-controlled callback could also expose an OAuth authorization code if the flow delivers one to that destination.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Register permitted callback URIs for each OAuth client and require an exact match before authorization.
2. Reject requests containing unregistered redirect URIs, including changes to the scheme, host, port, or path.
3. Validate the redirect URI again when completing the authorization flow.
4. Use PKCE for authorization-code flows and bind authorization codes to the client and registered callback URI.
5. Add tests for modified callback hosts and other redirect URI variations.
