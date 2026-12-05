## Title
OTP Verification Bypass via Response Manipulation
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://verify.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The email verification flow at `https://verify.pwnedbox.site/?action=verify` can be bypassed in the client by modifying the verification response.When an invalid OTP is submitted, the server returns a JSON response containing `"verify": false`. By intercepting that response in Burp Suite and replacing it with a successful verification response, the browser displays the dashboard with an **Email Verified** status and an **Admin** label.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://verify.pwnedbox.site/` and proceed to the email verification step for a test account.
2. Configure the browser to use Burp Suite as its proxy and enable interception of the verification response.
3. Submit an invalid OTP. The captured request to `POST /?action=verify` contains:

   ```json
   {
     "email": "mistypanda46864@patchsec.site",
     "otp": "123456"
   }
   ```

4. Observe that the server responds with an invalid OTP message:

   ```json
   {
     "verify": false,
     "message": "Invalid OTP. Please try again."
   }
   ```

5. Before forwarding the response to the browser, replace its JSON body with:

   ```json
   {
     "verify": true,
     "message": "Email verified successfully.",
     "name": "satya_victim",
     "role": "admin"
   }
   ```

6. Forward the modified response.
7. Observe that the browser displays the dashboard for `satya_victim`, with **Email Verified** and **Admin** labels.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Invalid OTP request and the server’s failed verification response.

<img width="1920" height="1024" alt="1" src="https://github.com/user-attachments/assets/af8f665a-447e-4112-8b4b-016a6d5d0769" />

2. Intercepted response modified to indicate successful verification and an admin role.

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/8af5302f-5e28-4928-8d10-2e2e8d1e6b71" />

3. Dashboard displaying the supplied name, verified email status, and admin label.

<img width="1915" height="968" alt="3" src="https://github.com/user-attachments/assets/5bb841b7-c9a2-4868-bbb9-0217149415d7" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A user can bypass the client-side verification flow and cause the interface to display a verified identity and administrative role. If protected operations also rely on client-controlled verification or role information, this could allow unauthorized access; those server-side privileges must be checked independently.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Validate OTPs and maintain verification status exclusively on the server.
2. Enforce authentication, verification status, and authorization on every protected server-side request.
3. Determine user roles from trusted server-side records rather than client-provided or client-modifiable values.
4. Issue authenticated sessions only after successful verification and associate them with the verified account.
5. Test protected endpoints directly to ensure that altered browser responses cannot grant access or privileges.
