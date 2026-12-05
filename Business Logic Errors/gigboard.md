## Title
Free Trial Abuse via Request Replay and trial_days Tampering Grants Unlimited Pro Access
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://gigboard.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Pro trial endpoint at `https://gigboard.pwnedbox.site/upgrade/trial` accepts a client-controlled `trial_days` parameter when starting a subscription trial. The upgrade page advertises a seven-day free trial followed by a ₹999 monthly charge.An authenticated user can intercept the trial request and replace the intended value of `7` with a much larger number. After the modified request was submitted, the application redirected to the analytics page and activated the Pro trial. The resulting page did not display a trial expiration date, so the actual duration granted was not confirmed.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://gigboard.pwnedbox.site` and sign in as `satya_victim` using an account that has not started its trial.
2. Open `https://gigboard.pwnedbox.site/upgrade`. Confirm that the account is on the Free plan and that the Pro offer specifies a seven-day free trial.
3. Enable request interception in Burp Suite and click **Start 7-Day Free Trial**.
4. Intercept the `POST` request to `/upgrade/trial`. Its form body includes the plan and intended trial duration:

   ```text
   _csrf=<your-csrf-token>&plan=pro&trial_days=7
   ```

5. Change `trial_days` to a much larger value while keeping the valid session and CSRF token:

   ```text
   _csrf=<your-csrf-token>&plan=pro&trial_days=99999999999999
   ```

6. Forward the modified request. The server responds with `302 Found` and redirects the browser to `/analytics`.
7. Observe the message that the Pro trial has started, the Pro account badge, and access to the seller analytics page. Check the stored trial expiration separately to determine whether the supplied duration was actually used.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the Free account and the advertised seven-day Pro trial.

<img width="1920" height="964" alt="2" src="https://github.com/user-attachments/assets/e6a56803-d1fb-4a22-94dc-9e68d474281e" />

2. The second screenshot shows the intercepted trial request with `trial_days=7`.

<img width="1920" height="1019" alt="3" src="https://github.com/user-attachments/assets/43b18d18-61bc-4dd7-87a8-9f0f4c2ea12b" />

3. The third screenshot shows the modified duration and the server's redirect response.

<img width="1920" height="1021" alt="4" src="https://github.com/user-attachments/assets/708b7a16-ced9-4a93-b6b9-033e4710bf7c" />

4. The fourth screenshot shows the activated Pro trial and seller analytics page.

<img width="1920" height="962" alt="5" src="https://github.com/user-attachments/assets/4731fd5f-799c-4ead-93bd-a3d03985cd12" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An authenticated user can submit a trial duration that differs from the advertised seven-day limit while starting a Pro trial. If the server uses the supplied value to calculate expiration, this could extend access to paid features without the intended subscription charge.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Set trial duration on the server from trusted subscription rules rather than accepting it from the client.
2. Reject requests containing unexpected or invalid trial-duration values.
3. Enforce trial eligibility and expiration checks on the server for Pro features.
4. Add tests covering modified, excessively large, and missing trial-duration parameters.
5. Review existing trial records for expiration dates that exceed the authorized period.
