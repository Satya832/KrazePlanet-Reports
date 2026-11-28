## Title
Open Redirect in Logout & Login
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://expedia.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application at `https://expedia.pwnedbox.site/` accepts external redirect destinations in two authentication-related flows. The login page uses the `rurl` parameter to redirect a user after sign-in, while the `logout` parameter on the home page can also direct the browser to an external URL. In both demonstrated cases, supplying `https://evil.com` causes the browser to navigate to that site. An attacker can therefore create links beginning with the application’s domain that lead users to an external destination.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://expedia.pwnedbox.site/` and use an existing account.
2. Open the following login URL:
   ```text
   https://expedia.pwnedbox.site/login?rurl=https://evil.com
   ```
3. Enter the account credentials and select **Sign in**.
4. Observe that the browser navigates to `evil.com` after sign-in.
5. Return to the application and locate **Sign out** in the account menu.
6. Open the following modified logout URL:
   ```text
   https://expedia.pwnedbox.site/?logout=https://evil.com
   ```
7. Observe that the browser again navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the lab home page and sign-in option.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/c96c39fa-1073-4a97-8afe-e115f73e71ec" />

2. The second screenshot shows the login URL with an external `rurl` destination.

<img width="1920" height="972" alt="2" src="https://github.com/user-attachments/assets/db150211-d59c-440b-a305-cc89767b53e5" />

3. The third screenshot shows credentials entered on the login page.

<img width="1920" height="977" alt="3" src="https://github.com/user-attachments/assets/16380120-fae3-41ef-9762-eebfe7fd377d" />

4. The fourth screenshot shows the browser redirected to `evil.com` after sign-in.

<img width="1920" height="970" alt="4" src="https://github.com/user-attachments/assets/1f5a6976-b823-44cc-8fb1-5ce04c225772" />

5. The fifth screenshot shows the signed-in account menu and sign-out option.

<img width="1920" height="971" alt="5" src="https://github.com/user-attachments/assets/595a194c-388e-44ec-9e12-388f9b048ca3" />

6. The sixth screenshot shows the modified logout URL.

<img width="1920" height="970" alt="6" src="https://github.com/user-attachments/assets/f8b91a50-a2da-4f47-bbf7-a0a18b000718" />

7. The seventh screenshot shows the browser redirected to `evil.com` after the logout request.

<img width="1920" height="967" alt="7" src="https://github.com/user-attachments/assets/2ae7401c-210c-4794-bbfd-3c5d6eb36fd6" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can distribute a link that starts with the application’s domain but redirects a user to an external website. This could facilitate phishing by making the initial link appear trustworthy. In the login flow, the redirection occurs after the user signs in, which may make the external destination appear connected to the normal authentication process.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Do not use the `rurl` or `logout` parameter directly as an unrestricted redirect destination.
2. Prefer fixed destinations or server-side identifiers mapped to approved pages.
3. If redirect URLs are necessary, parse them and validate their schemes and hosts against a strict allowlist.
4. Reject external, malformed and protocol-relative destinations when only local redirects are intended.
5. Test both login and logout flows with unapproved destinations to verify that redirects are blocked.
