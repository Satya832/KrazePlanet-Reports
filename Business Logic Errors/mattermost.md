## Title
Bypass Email Verification in Customer Portal
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mattermost.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The email verification workflow at `https://mattermost.pwnedbox.site` accepts a verification code issued for one email address during the registration of another address.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://mattermost.pwnedbox.site` and begin registration using `victim@gmail.com`.
2. Note the six-digit verification code displayed in the lab’s inbox. In this test, the victim’s code was:

   ```text
   696678
   ```

3. Start a separate registration using `attacker@gmai.com`. The lab displays a different code for this address, which was `739584` in the test.
4. On the attacker’s verification screen, enter the code issued for the victim instead:

   ```text
   696678
   ```

5. Submit the code using **Verify & Continue**.
6. Observe that the application proceeds to the account dashboard, where the contact information shows `satya_attacker` and `attacker@gmai.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the verification code issued for `victim@gmail.com`.

<img width="1920" height="968" alt="1act" src="https://github.com/user-attachments/assets/03afd1e4-0428-4fda-b85b-a1c4edec4cc1" />

2. The second screenshot shows that code entered for `attacker@gmai.com`, despite the attacker registration having a different code.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/a432981b-8047-4945-bc76-0bff4756091e" />

3. The third screenshot shows the attacker’s account dashboard after verification.

<img width="1920" height="966" alt="3" src="https://github.com/user-attachments/assets/4e3aebd5-106f-47e6-8a77-486c757aed26" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A verification code issued for one registration can be used to complete verification for a different email address. This weakens the email ownership check and allows an account to proceed without using the code issued for its own address.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Bind each verification code to its specific registration and email address on the server.
2. Validate the code, associated account, expiration, and intended verification action together.
3. Make verification codes single-use and invalidate them after successful verification.
4. Apply expiration periods and rate limits to verification attempts.
5. Add tests confirming that a code issued for one email cannot verify another registration.
