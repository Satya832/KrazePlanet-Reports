## Title
Phone OTP Bypass via Response Manipulation
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mobile.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The phone verification flow at `https://mobile.pwnedbox.site/?action=verify` can be bypassed in the client by modifying the OTP verification response.When an incorrect OTP is submitted, the server returns a JSON response with `"verify": false`. If that response is intercepted and changed to indicate success, the browser proceeds to the account interface and displays the phone number as verified.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://mobile.pwnedbox.site/` and proceed to phone number verification.
2. Configure the browser to use Burp Suite as its proxy and enable interception of the verification response.
3. Submit the test phone number and an incorrect OTP. The captured request to `POST /?action=verify` contains:

   ```json
   {
     "phone": "+911234567890",
     "otp": "123456"
   }
   ```

4. Observe the server’s response indicating that the OTP is incorrect:

   ```json
   {
     "verify": false,
     "message": "Incorrect OTP. Please try again."
   }
   ```

5. Before forwarding the response to the browser, replace its JSON body with:

   ```json
   {
     "verify": true,
     "message": "OTP Verified Successfully"
   }
   ```

6. Forward the modified response to the browser.
7. Observe that the account interface appears and displays the phone number with a **Number Verified** label.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Incorrect OTP request and the server’s failed verification response.

<img width="1908" height="1020" alt="2" src="https://github.com/user-attachments/assets/7a833a4a-52c1-4578-8992-ec5de506c1ab" />

2. Intercepted response modified to indicate successful OTP verification.

<img width="1920" height="1021" alt="3" src="https://github.com/user-attachments/assets/93b1823b-462f-401c-aeda-8c0ae24da803" />

3. Account interface displaying the test phone number as verified.

<img width="1920" height="965" alt="4" src="https://github.com/user-attachments/assets/4b807703-4048-4e2d-a418-a973a2165bba" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A user can bypass the client-side phone verification flow and cause the interface to display an unverified number as verified. If protected operations rely on this client-side status instead of server-side verification, unauthorized actions could become possible.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Validate OTPs and maintain phone verification status exclusively on the server.
2. Associate successful verification with the correct account and phone number in server-side records.
3. Enforce authentication and verification checks on every protected server-side request.
4. Issue an authenticated session only after the required server-side verification succeeds.
5. Test protected endpoints directly to ensure that modifying a browser response cannot grant access or verification privileges.
