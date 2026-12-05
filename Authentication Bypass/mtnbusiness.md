## Title
Authentication Bypass Leads to Complete Account Takeover
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://mtnbusiness.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The login endpoint at `https://mtnbusiness.pwnedbox.site/app/login` accepts a client-controlled `gateway` parameter. Changing its value from `false` to `true` while replacing the login email with another account’s email causes the server to return that account’s information.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://mtnbusiness.pwnedbox.site/` and initiate a login using the attacker test account.
2. Configure the browser to use Burp Suite as its proxy and intercept the POST request to `/app/login`.
3. Observe that the original request contains the attacker’s email and password, with the `gateway` value set to `false`.
4. Replace the email with the victim test account’s email and change `gateway` to `true`, while retaining the attacker’s password:

   ```json
   {
     "params": {
       "updates": [
         {
           "param": "user",
           "value": {
             "userEmail": "victim@mtnbusiness.com",
             "userPassword": "attacker@1234"
           },
           "op": "a"
         },
         {
           "param": "gateway",
           "value": true,
           "op": "a"
         }
       ]
     }
   }
   ```

5. Forward the modified request.
6. Observe that the server responds with `"error": false` and returns the victim’s name, email, company, balance, and campaign information.
7. Forward the response and observe that the browser displays the **Victim Test** dashboard, including the wallet balance and active campaigns.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Original attacker login request with `gateway` set to `false`.

<img width="1920" height="1022" alt="2" src="https://github.com/user-attachments/assets/0977703d-a7c7-4a0d-a3a0-cd6428ca47d1" />

2. Modified request with the victim’s email and `gateway` set to `true`, followed by the victim’s details in the server response.

<img width="1920" height="1021" alt="3" src="https://github.com/user-attachments/assets/9c1693a9-6ff1-4443-8666-84c1922b61f5" />

3. Dashboard displaying the victim’s profile, wallet balance, and campaigns.

<img width="1920" height="968" alt="4" src="https://github.com/user-attachments/assets/09aecfc8-45f4-4749-b93f-57883fe0d827" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can retrieve another user’s account information without supplying that user’s password. The exposed information includes profile details, wallet balance, and advertising campaign data. The attacker can also display the victim’s dashboard using the returned information.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Verify the submitted credentials against the requested account on the server for every login.
2. Do not allow a client-supplied `gateway` flag to bypass authentication.
3. If gateway authentication is required, authenticate the gateway using trusted server-to-server credentials and validate its asserted identity.
4. Enforce authorization on every account data request using the authenticated server-side identity.
5. Review authentication logs for suspicious gateway-enabled login attempts and unauthorized account access.
