## Title
Slack - Race Condition in Account Creation Survey (Unlimited Credits)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://race-condition.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The billing endpoint at `https://race-condition.pwnedbox.site/billing.php` was tested using parallel requests from the same session. After the test, the workspace displayed a balance of **$1,100 Credits**. The demonstrated request is a `GET` request to the billing page, sent as part of a group of 21 parallel requests. This behavior suggests a race condition affecting credit handling, although the initial balance and individual credit updates are not shown in the provided evidence.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://race-condition.pwnedbox.site/` and access a workspace.
2. Note the workspace’s current credit balance before testing.
3. Open the billing page and capture its request using Burp Suite.
4. Send the request to Repeater. The request shown in the test is:

   ```http
   GET /billing.php HTTP/2
   Host: race-condition.pwnedbox.site
   Cookie: PHPSESSID=<your-session-cookie>
   ```

5. Add 21 copies of the request to a Repeater group, using the same workspace session.
6. Select **Send group (parallel)** to issue the requests concurrently.
7. Return to `https://race-condition.pwnedbox.site/index.php` and check the credit balance.
8. Compare the resulting balance with the initial balance to determine whether concurrent requests caused additional credits to be applied.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows 21 billing requests grouped in Burp Repeater and the **Send group (parallel)** option.

<img width="1920" height="1021" alt="1" src="https://github.com/user-attachments/assets/5d22ddbd-9383-4248-a603-79caa03ea8c4" />

2. The second screenshot shows the workspace displaying **$1,100 Credits**.

<img width="1920" height="965" alt="2" src="https://github.com/user-attachments/assets/776c279f-7de5-49fc-ae30-f9a21167e703" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
If parallel billing requests apply credits more than once, a user could obtain an unintended credit balance. This could undermine billing controls and allow use of credits that were not legitimately granted.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Ensure credit eligibility checks and balance updates are performed atomically.
2. Use transactions and appropriate locking or conditional updates to prevent duplicate credit grants.
3. Apply an idempotency control or unique database constraint to operations that should occur only once.
4. Avoid performing credit-changing operations as a side effect of a page-loading `GET` request.
