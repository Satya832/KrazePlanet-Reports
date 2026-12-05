## Title
Email Verification code bypass in account registration process
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hackers.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The email verification flow at `https://hackers.pwnedbox.site/api/verify/confirm` can be bypassed in the client by modifying the response to an incorrect verification code.The server responds to an invalid code with `"success": false`. When this response is intercepted and changed to indicate success, the browser proceeds to the account dashboard and displays an **Email verified** label.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://hackers.pwnedbox.site/` and proceed through account registration to the **Verify your email** step.
2. Configure the browser to use Burp Suite as its proxy and enable interception of the verification response.
3. Enter the incorrect code `123456` and submit it. The captured POST request to `/api/verify/confirm` contains:

   ```json
   {
     "email": "crispcomet76656@patchsec.site",
     "code": "123456"
   }
   ```

4. Observe the server’s failed verification response:

   ```json
   {
     "success": false,
     "message": "The verification code you entered is incorrect or has expired."
   }
   ```

5. Before forwarding the response, replace its JSON body with:

   ```json
   {
     "success": true,
     "message": "OTP Verified Successfully."
   }
   ```

6. Forward the modified response to the browser.
7. Observe that the browser displays the account dashboard for `satya_victim` with an **Email verified** label.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Incorrect verification code and the server’s failed response.

<img width="1920" height="968" alt="2" src="https://github.com/user-attachments/assets/892e3bf2-1155-4a62-96d7-3e80f0c53230" />

2. Intercepted response modified to indicate successful verification.

<img width="1920" height="970" alt="3" src="https://github.com/user-attachments/assets/ee934f8a-054b-4fcc-a709-06c9e29fca44" />

3. Account dashboard displaying the **Email verified** label.

<img width="1920" height="967" alt="4" src="https://github.com/user-attachments/assets/fa03c05a-5bb9-4506-89a7-4916b6f6ae78" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A user can bypass the client-side email verification step and display the account dashboard with a verified label without entering a valid code. If account features rely on that client-side status rather than server-side verification, they could be available to users who have not proven ownership of their email address.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Validate verification codes and maintain email verification status exclusively on the server.
2. Associate successful verification with the correct account and email address in server-side records.
3. Enforce verification and authorization checks on every protected server-side request.
4. Do not activate verification-dependent features solely because the client displays a success response.
5. Test protected endpoints directly to confirm that modifying the response cannot grant server-side verification or access.
