## Title
Source Code Viewer - Basic cURL SSRF
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://viewer.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the webhook testing feature at `https://viewer.pwnedbox.site/`. The application accepts user-supplied URLs via the `webhook_url` parameter and initiates server-side HTTP requests without validating the protocol scheme or destination host. Additionally, the endpoint processes non-HTTP URI schemes such as `file://` and reflects the fetched content directly back into the HTTP response preview. This lack of input validation and scheme restriction allows arbitrary external network interactions as well as direct reading of local server files.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the Webhooks management section at `https://viewer.pwnedbox.site/`.
2. Enter an out-of-band callback URL (e.g., Burp Collaborator) into the "Webhook Endpoint URL" field and trigger "Send Test Event".
3. Check the callback listener to confirm that the server initiates outbound DNS and HTTP requests.
4. Intercept the test event request in a proxy and modify the `webhook_url` parameter to use the file protocol: `file:///etc/passwd`.
5. Forward the request and inspect the response body to observe the disclosure of local system files.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Webhook test interface configured with an external Collaborator endpoint:  

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/53ff86dc-ba6b-4951-87b5-be3feb06d48e" />

2. Burp Collaborator log confirming out-of-band HTTP and DNS interactions from the server:  

<img width="1920" height="1019" alt="2" src="https://github.com/user-attachments/assets/5110162b-922b-4199-99c8-d24531d9e4d6" />

3. Intercepted HTTP response showing local file disclosure (`/etc/passwd`) via the `file://` wrapper:  

<img width="1920" height="1022" alt="3" src="https://github.com/user-attachments/assets/8df7222d-d86b-44ea-8b73-02a5f58d78e5" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An authenticated user can exploit this vulnerability to read arbitrary local system files accessible by the web server process, potentially exposing sensitive credentials, configuration files, and system information. Furthermore, attackers can leverage the SSRF capability to map internal network infrastructure, access restricted cloud metadata endpoints, interact with non-public internal services, and bypass perimeter firewall restrictions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Restrict allowed URI schemes strictly to `http` and `https`, completely disabling unsupported protocols such as `file://`, `gopher://`, and `ftp://`.
2. Implement a strict allowlist for permitted webhook destinations or domain endpoints where applicable.
3. Validate and sanitize destination IP addresses to ensure requests to loopback addresses (`127.0.0.1`), private RFC 1918 subnets, and cloud metadata services (`169.254.169.254`) are blocked.
4. Avoid returning raw response bodies or file contents from webhook verification endpoints directly to the client interface.
