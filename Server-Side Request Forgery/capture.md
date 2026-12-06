## Title
Screenshot Tool - URL to Image
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://capture.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the link preview feature at `https://capture.pwnedbox.site/`. The application accepts user-supplied URLs via the `url` parameter and performs server-side fetches without validating destination addresses or restricting URI schemes. Additionally, the backend supports unsupported protocols such as the `file://` scheme and renders the retrieved data directly into the HTTP response body inside the `raw-response` container. Consequently, an attacker can force the server to perform arbitrary outbound requests or read sensitive files directly from the underlying filesystem.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the post creation interface at `https://capture.pwnedbox.site/`.
2. Input an out-of-band interaction URL (e.g., Burp Collaborator) into the "Link URL" field and click "Generate Preview".
3. Check the Burp Collaborator client to observe incoming DNS and HTTP requests initiated by the server.
4. Intercept the preview generation request in Burp Suite and change the `url` POST parameter to `file:///etc/passwd`.
5. Forward the request and inspect the response body to view the disclosed contents of the `/etc/passwd` file.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Link preview form submitted with an out-of-band Collaborator URL:  

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/3f07865d-28ab-4778-934d-f2069e013f9b" />

2. Burp Collaborator confirming out-of-band DNS and HTTP interactions initiated by the server:  

<img width="1920" height="1022" alt="2" src="https://github.com/user-attachments/assets/15ff7e72-6162-486d-acb2-02f6914b3354" />

3. Intercepted HTTP response disclosing the server's local `/etc/passwd` file via the `file://` scheme:  

<img width="1920" height="1019" alt="3" src="https://github.com/user-attachments/assets/e053457e-0119-41c9-b634-96d5c813e8f6" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An authenticated user can exploit this vulnerability to read arbitrary local system and application files, potentially exposing sensitive configuration data, application source code, and system credentials. Furthermore, attackers can leverage the SSRF capability to pivot into internal networks, scan non-routable internal IP addresses, interact with unauthenticated internal administrative services, and query cloud metadata endpoints (e.g., `169.254.169.254`) to obtain cloud infrastructure credentials.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Restrict accepted URL schemes strictly to `http` and `https`, explicitly disabling local schemes like `file://`, `gopher://`, and `dict://`.
2. Validate destination IP addresses post-DNS resolution to block connections to loopback ranges (`127.0.0.0/8`), private networks (RFC 1918), and link-local addresses (`169.254.169.254`).
3. Implement DNS rebinding protections by re-verifying the resolved IP address immediately before dispatching the outbound connection.
4. Avoid returning raw response bodies and server-fetched file contents directly within the client-side HTML output.
