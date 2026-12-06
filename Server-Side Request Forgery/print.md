## Title
PDF Generator - URL to PDF
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://print.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the DocuGen invoice generation feature at `https://print.pwnedbox.site/`. The application accepts user-supplied URLs via the `url` parameter during logo fetching and performs backend requests without validating destination addresses or restricting protocol schemes. Additionally, the backend supports local URI schemes like `file://` and reflects the retrieved content directly within the response body inside the `raw-panel` container. This lack of validation allows attackers to force the server to initiate arbitrary external network requests and disclose sensitive local server files.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the Invoice Builder interface at `https://print.pwnedbox.site/`.
2. Intercept the HTTP POST request triggered when fetching a company logo with the parameters `content_type=Company+Logo`, `url=<target_url>`, and `fetch=1`.
3. Set the `url` parameter to an out-of-band callback URL (e.g., Burp Collaborator) and submit the request.
4. Verify in the Burp Collaborator client that incoming DNS and HTTP interactions are initiated by the server.
5. Modify the `url` parameter to use the local file protocol: `file:///etc/passwd`.
6. Forward the request and inspect the response body to observe the disclosed `/etc/passwd` file within the `raw-panel` element.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Intercepted POST request fetching a remote logo using an external Collaborator URL:  

<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/b6d58217-019b-48f9-949f-132d7d0c6b66" />

2. Burp Collaborator log confirming out-of-band DNS and HTTP interactions from the server:  

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/dad4f17b-2cdc-4a6d-8ea8-b15e7612a63f" />

3. Response disclosing the server's `/etc/passwd` system file via the `file://` scheme:  

<img width="1920" height="1021" alt="3" src="https://github.com/user-attachments/assets/432e94dd-52d5-456f-96f6-6c11863faaa5" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to read sensitive local system files directly from the underlying filesystem, potentially exposing system credentials, environment configuration files, and application source code. Additionally, the SSRF capability allows attackers to scan internal networks, access non-public administrative services running on internal ports, and query cloud metadata services (e.g., `169.254.169.254`) to extract sensitive cloud credentials.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Restrict accepted URI schemes strictly to `http` and `https`, explicitly disabling local wrappers such as `file://`, `phar://`, and `gopher://`.
2. Validate resolved IP addresses after DNS resolution to block requests destined for loopback addresses (`127.0.0.0/8`), RFC 1918 private IP ranges, and cloud metadata services (`169.254.169.254`).
3. Implement a DNS rebinding defense mechanism by validating IP addresses immediately prior to dispatching outbound connections.
4. Avoid rendering raw server-fetched content or file streams directly within client-facing HTML templates.
