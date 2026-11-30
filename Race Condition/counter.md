## Title
CodeShack - Race Condition in OTP Resend Limit Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://counter.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The verification page displays a limit of three code resends. However, sending multiple resend requests in parallel allows more requests to succeed than the displayed limit permits. In the demonstrated test, a group of 15 parallel requests was sent using the same session. A successful response reported a `resend_count` of `8`, and the test inbox contained 10 messages. This shows that concurrent requests can bypass the intended resend restriction.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit `https://counter.pwnedbox.site/register.php` and register a test account using an email address you control.
2. After registration, open the verification page at `https://counter.pwnedbox.site/verify.php`.
3. Observe that the page displays **3 resends left** beside the **Resend Code** option.
4. Using Burp Suite, capture a resend request and send it to Repeater. The relevant request is:

   ```http
   POST /resend.php HTTP/2
   Host: counter.pwnedbox.site
   Cookie: PHPSESSID=<your-session-cookie>
   Content-Length: 0
   ```

5. Add 15 copies of the request to a Repeater group, retaining the same session cookie.
6. Select **Send group (parallel)** to submit the requests concurrently.
7. Inspect the responses and refresh the test inbox. A successful response can show a resend count exceeding the limit, while the inbox receives multiple verification messages.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the test account registration form.

<img width="1918" height="968" alt="1" src="https://github.com/user-attachments/assets/e22d54c8-3c0a-4cf5-9407-a74bfaca2fb3" />

2. The second screenshot shows the verification page with three resends remaining.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/7024e707-bc16-495d-b0a0-7eeaf757a920" />

3. The third screenshot shows the parallel request group, a successful response with `resend_count: 8`, and 10 messages in the test inbox.

<img width="1920" height="1021" alt="3" src="https://github.com/user-attachments/assets/ce25545c-1c9a-4ffc-83e8-092d5a4afcc3" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can bypass the intended resend limit and trigger additional verification emails. Repeated abuse can flood a recipient’s inbox and consume the application’s email delivery resources.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce the resend limit and cooldown atomically on the server.
2. Use a database transaction, conditional update, or appropriate locking to prevent concurrent requests from passing the same limit check.
3. Apply server-side rate limits per account and email address, with additional controls where appropriate.
4. Ensure that requests exceeding the limit do not send an email.
