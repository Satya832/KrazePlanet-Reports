## Title
Authentication bypass leads to Information Disclosure
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://airforce.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The current-user check at `https://airforce.pwnedbox.site/api/v2.0/users/current` can be bypassed in the client by modifying its intercepted response.An unauthenticated GET request receives `HTTP/2 401 Unauthorized` and an `UNAUTHORIZED` error. Changing the response status to `200 OK` and removing the error body causes the browser to display the Harbor administration interface as `admin`.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://airforce.pwnedbox.site/` without signing in.
2. Configure the browser to use Burp Suite as its proxy and enable interception of responses.
3. Intercept the response to:

   ```http
   GET /api/v2.0/users/current HTTP/2
   Host: airforce.pwnedbox.site
   ```

4. Observe that the server returns `HTTP/2 401 Unauthorized` with the following error:

   ```json
   {
     "errors": [
       {
         "code": "UNAUTHORIZED",
         "message": "UnAuthorize"
       }
     ]
   }
   ```

5. Before forwarding the response, change the status from `401 Unauthorized` to `200 OK` and remove the JSON error body.
6. Forward the modified response to the browser.
7. Observe that the administration interface appears with the user shown as `admin` and a project table containing both public and private entries.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Current-user request and the server’s unauthorized response.

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/7d8a5506-addf-4a0d-8273-1613058f5cc8" />

2. Intercepted response changed to `200 OK` with the error body removed.

<img width="1920" height="1018" alt="3" src="https://github.com/user-attachments/assets/9fe5ac53-1eef-4c58-832b-8e7b9aed8a63" />

3. Administration interface displaying the admin label and project information.

<img width="1920" height="969" alt="4" src="https://github.com/user-attachments/assets/e5cacdea-db49-4ca5-88a7-82f7677048c7" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An unauthenticated user can bypass the client-side authentication check and display the administration interface. The interface exposes project names and metadata, including entries marked private. Administrative functions could also be exposed if they rely on the client-side check instead of server-side authorization.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce authentication and authorization on every protected page, API endpoint, and administrative action.
2. Return private project information only to users with appropriate server-side permissions.
3. Do not use a client-visible HTTP status or interface state as the sole authorization check.
4. Derive the current user and their role from a valid server-side session or securely validated token.
5. Test project and administration endpoints directly to verify that modifying a response cannot grant server-side access.
