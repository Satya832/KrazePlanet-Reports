## Title
Port-based Timing Attack
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://scanner.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the service monitoring feature at `https://scanner.pwnedbox.site/`. The application accepts user-supplied endpoints via the `url` POST parameter during health check requests without restricting protocol schemes or network destinations. In addition to initiating outbound requests to external hosts, the backend resolves local protocol schemes such as `file://`. The retrieved file contents are subsequently reflected back within the `raw-panel` HTML element, allowing unauthenticated local file disclosure.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Intercept the HTTP POST request triggered during the health check execution at `https://scanner.pwnedbox.site/`.
2. Supply an out-of-band callback URL (e.g., Burp Collaborator) in the `url` parameter with `health_check=1`.
3. Check the Burp Collaborator client to verify incoming DNS and HTTP interactions initiated by the server.
4. Modify the `url` parameter to specify a local file path using the file URI scheme: `file:///etc/passwd`.
5. Forward the request and inspect the response body to observe the contents of the `/etc/passwd` file within the `raw-panel` container.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Intercepted health check request initiating an out-of-band request to Burp Collaborator:  

<img width="1920" height="1024" alt="1" src="https://github.com/user-attachments/assets/93aeae0c-19d2-474d-b122-05a2833b6c5a" />

2. Burp Collaborator client recording incoming DNS and HTTP interactions from the server:  

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/c968e984-f4a2-489c-884c-5e6d1042d5e9" />

3. HTTP response demonstrating local file disclosure (`/etc/passwd`) via the `file://` scheme:

<img width="1920" height="1022" alt="3" src="https://github.com/user-attachments/assets/6d58a797-87da-4a82-91e2-3dc065680916" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to read sensitive operating system and configuration files directly from the host filesystem, potentially exposing system credentials, internal host configurations, and application source code. Furthermore, the SSRF primitive allows attackers to perform internal port scanning, query non-public internal administrative services, and target cloud instance metadata endpoints (such as `169.254.169.254`) to extract sensitive cloud identity and access tokens.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Restrict accepted URI schemes strictly to `http` and `https`, explicitly rejecting unsupported protocols like `file://` and `gopher://`.
2. Validate resolved IP addresses against a strict network blocklist to prevent access to loopback (`127.0.0.0/8`), private subnets (RFC 1918), and link-local ranges (`169.254.169.254`).
3. Prevent DNS rebinding attacks by verifying the resolved destination IP address immediately before opening the connection.
4. Disable raw response rendering so that external or fetched response data is never directly exposed in the client-facing HTML output.
