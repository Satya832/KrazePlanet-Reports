## Title
Hacker101 CTF - Race Condition in Flag Submission
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://dropper.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The **A little something to get you started** trivial challenge contains one flag worth one point. However, submitting that same flag in parallel causes the application to count it multiple times. Before the test, the trivial challenge showed **0 / 1** completions and the player had **0 / 26** points toward the next private invitation. After nine parallel submissions of the sample trivial flag, the challenge showed **9 / 1** completions and the player had **9 / 26** points.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit `https://dropper.pwnedbox.site/` and sign in to a test account.
2. Confirm that the trivial challenge **A little something to get you started** shows **0 / 1** completions.
3. Enter the sample trivial flag in the **Submit Flag** field:

   ```text
   FLAG^a1b2c3d4e5f6g7h8^
   ```

4. Capture the submission request using Burp Suite and send it to Repeater. The relevant request is:

   ```http
   POST /submit.php HTTP/2
   Host: dropper.pwnedbox.site
   Cookie: PHPSESSID=<your-session-cookie>
   Content-Type: application/x-www-form-urlencoded

   flag=FLAG%5Ea1b2c3d4e5f6g7h8%5E
   ```

5. Add nine copies of the request to a Repeater group, keeping the same session cookie and flag value.
6. Select **Send group (parallel)** to submit the requests concurrently.
7. Return to the home page and refresh it. Observe that the trivial challenge now shows **9 / 1** completions and the player has **9 / 26** points.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the sample trivial flag and the initial **0 / 1** completion count.

<img width="1919" height="967" alt="1" src="https://github.com/user-attachments/assets/305658c1-3f08-47e0-93c1-84713b5d4d59" />

2. The second screenshot shows nine identical flag submissions grouped in Burp Repeater.

<img width="1920" height="1022" alt="2" src="https://github.com/user-attachments/assets/aee10d27-3193-4500-9946-b600d03d4812" />

3. The third screenshot shows the trivial challenge with **9 / 1** completions and nine points.

<img width="1920" height="974" alt="3" src="https://github.com/user-attachments/assets/a9d8c1d3-381b-49cd-8482-3e387c42a7fd" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A player can receive multiple points for the same trivial flag instead of the intended single point. This undermines the accuracy of challenge completion records and allows players to make unintended progress toward private invitations without completing additional flags.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce a unique completion record for each player and flag.
2. Award points only when a new completion record is successfully created.
3. Perform the completion check, record creation, and point update atomically.
4. Use database transactions and uniqueness constraints to prevent concurrent duplicate submissions.
