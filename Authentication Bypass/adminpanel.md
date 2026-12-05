## Title
Admin Authentication Bypass Lead to Admin Account Takeover
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://adminpanel.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The login flow at `https://adminpanel.pwnedbox.site/?action=login` can be bypassed in the client by modifying the server’s response.A login attempt using the test credentials returns `"status": false` and a message stating that the username and password do not match. Changing the intercepted response to `"status": true` causes the browser to display the shipment administration dashboard.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://adminpanel.pwnedbox.site/`.
2. Configure the browser to use Burp Suite as its proxy and enable interception of the login response.
3. Submit the following test credentials through the admin login form:

   ```json
   {
     "UserName": "satya_victim",
     "Password": "123456"
   }
   ```

4. Intercept the response to `POST /?action=login`. The server returns a failed login response:

   ```json
   {
     "status": false,
     "errorMessage": "Username and Password does not match."
   }
   ```

5. Before forwarding the response, replace its JSON body with:

   ```json
   {
     "status": true
   }
   ```

6. Forward the modified response to the browser.
7. Observe that the administration dashboard appears with an **Administrator** label, shipment reports, and delete links.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Login attempt and intercepted response showing that the credentials do not match.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/390102b7-4a17-4b6e-9eaa-232956f56a97" />

2. Request containing the test credentials and response modified to indicate success.

<img width="1912" height="968" alt="2" src="https://github.com/user-attachments/assets/e1a2e1a2-cf86-4fc7-b6e5-9d8f161778a1" />

3. Administration dashboard displaying shipment reports and delete links.

<img width="1920" height="972" alt="3" src="https://github.com/user-attachments/assets/fe08470a-6cce-4c2a-a4a0-85e3ef971101" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A user can bypass the client-side login flow and display the administrative dashboard without valid credentials. The interface exposes shipment information, including tracking numbers and locations. If administrative actions rely on the client-side login status, they could also be accessible without authorization.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Authenticate credentials on the server and create a session only after successful authentication.
2. Enforce administrator authorization on every protected page, API request, and administrative action.
3. Keep sensitive shipment information out of responses available to unauthenticated users.
4. Do not rely on client-side login flags to control access to protected functionality.
5. Test the shipment and deletion endpoints directly to ensure that a modified login response cannot grant server-side access.
