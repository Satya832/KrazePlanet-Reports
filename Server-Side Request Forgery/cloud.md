## Title
AWS Metadata Filter Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://cloud.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the metadata retrieval feature of CloudLens at `https://cloud.pwnedbox.site/`. The application accepts arbitrary user-supplied URLs via the "Metadata URL" input field and performs backend HTTP requests to fetch external data. The backend does not properly restrict or validate destination hosts against an allowlist, allowing outbound requests to external attacker-controlled endpoints. Furthermore, the feature is designed to process internal cloud metadata queries, enabling external or unvalidated endpoints to return rendered response data directly within the application interface.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the CloudLens Instances dashboard at `https://cloud.pwnedbox.site/`.
2. Locate the "Fetch Instance Metadata" form and identify the "Metadata URL" input field.
3. Input an out-of-band callback URL (e.g., `http://<collaborator-id>.oastify.com/latest/meta-data/`).
4. Click the "Fetch" button to submit the request to the backend service.
5. Verify that the application indicates "Fetch Successful" and displays the remote content, while the Collaborator listener records incoming DNS and HTTP interactions.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. CloudLens metadata fetcher successfully requesting an external Collaborator endpoint and displaying the returned payload:  

<img width="1916" height="966" alt="1" src="https://github.com/user-attachments/assets/8f81a699-78e1-4a66-9ae7-9172b1ed5911" />

2. Burp Collaborator client recording incoming DNS and HTTP interactions initiated by the server:  

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/57656db0-d5cc-4617-818c-ffa0114683cd" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to force the server into performing arbitrary HTTP requests, effectively bypassing network boundary controls. Because this functionality interacts with instance metadata endpoints, an attacker can target the cloud metadata service (`169.254.169.254`) using standard or alternate IP encodings (such as decimal, octal, or hex formats) to retrieve temporary IAM role credentials, instance user-data, and API keys. Compromise of these credentials could lead to complete infrastructure takeover across the associated cloud environment.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement strict server-side destination validation, allowing queries only to pre-approved internal endpoints or removing direct user control over the target URL.
2. Enforce network egress controls and host-level firewall rules (e.g., `iptables`) to restrict access to the link-local metadata address (`169.254.169.254`).
3. Enable AWS IMDSv2 (or cloud platform equivalent) requiring a session token via `PUT` headers with hop limits set to 1 to block indirect SSRF access.
4. Avoid displaying raw backend HTTP response bodies and fetched content directly to the user interface.
