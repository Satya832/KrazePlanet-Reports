## Title
JSON Response Manipulation Leads to Admin Authentication Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hub.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The administrator login flow at `https://hub.pwnedbox.site/index.php` can be bypassed in the client by modifying the login response.A failed login returns a JSON response with `"status": "0"` and an empty `user_type`. When this response is intercepted and changed to indicate a successful administrator login, the browser displays the enterprise management console.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://hub.pwnedbox.site/`.
2. Configure the browser to use Burp Suite as its proxy and enable interception of the login response.
3. Enter `admin` as the username and submit a password through the administrator login form.
4. Intercept the response to the POST request at `https://hub.pwnedbox.site/index.php`. The server returns:

   ```json
   {
     "status": "0",
     "user_type": ""
   }
   ```

5. Before forwarding the response, replace its JSON body with:

   ```json
   {
     "status": "1",
     "user_type": "admin"
   }
   ```

6. Forward the modified response to the browser.
7. Observe that the browser displays the enterprise management console with an **ADMIN SESSION** label, user management table, and server status information.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Administrator login attempt and intercepted response indicating failure.

<img width="1920" height="973" alt="1" src="https://github.com/user-attachments/assets/8a8f2b7e-e0b8-45fa-8367-43606c087570" />

2. Login response modified to indicate success and an admin user type.

<img width="1920" height="967" alt="2" src="https://github.com/user-attachments/assets/4f70f396-1590-4603-9d15-a410416b0275" />

3. Enterprise management console displayed after forwarding the modified response.

<img width="1920" height="967" alt="3" src="https://github.com/user-attachments/assets/76f50f0d-f651-4b03-ab73-73147f7da750" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated user can bypass the client-side login flow and display the administrative console. The interface reveals user and server information. If administrative operations rely on client-side login status rather than server-side authorization, they could also be exposed to unauthorized users.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Authenticate credentials on the server and create a session only after successful authentication.
2. Enforce administrator authorization on every protected page, API request, and administrative action.
3. Store user roles in trusted server-side records rather than relying on client-controlled values.
4. Avoid including sensitive administrative data in responses accessible without authorization.
5. Test protected endpoints directly to confirm that a modified login response cannot grant server-side access.
