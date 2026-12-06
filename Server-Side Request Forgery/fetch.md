## Title
Domain Restriction Bypass with Redirects
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://fetch.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the callback URL testing feature at `https://fetch.pwnedbox.site/`. While the application enforces a domain allowlist requiring submitted URLs to reside under `secureauth.io`, the backend HTTP client automatically follows HTTP redirects without re-validating subsequent destination addresses. An attacker can supply an allowed endpoint that triggers an HTTP 302 redirect, forcing the backend server to follow the redirection chain to unintended locations. This behavior allows attackers to circumvent client-side domain restrictions and interact with arbitrary downstream endpoints.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the application management interface at `https://fetch.pwnedbox.site/`.
2. Locate the "Callback URL" input field under the SAML 2.0 configuration section.
3. Provide a permitted domain URL configured to issue an HTTP redirect (e.g., `http://secureauth.io/127.0.0.1`).
4. Click the "Test Callback" button to initiate backend verification.
5. Observe the "REDIRECT DETECTED" status and the execution of the request to the redirected destination within the test results.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Callback URL validator interface executing a redirect chain and returning destination response data: 

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/b8d50fdc-4213-4e7e-beb2-1e343a6d1046" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
By exploiting the server's redirect-following behavior, an attacker can bypass domain allowlist controls enforced on external inputs. This enables the attacker to force the server into initiating requests to internal network services, loopback interfaces, or cloud metadata endpoints (e.g., AWS IMDS) that are otherwise shielded by domain validation filters. Exposure of these internal assets can lead to the retrieval of sensitive cloud configuration details, unauthorized service interaction, and internal infrastructure reconnaissance.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Disable automatic redirect following within the backend HTTP client performing callback validation.
2. Re-validate all destination URLs against domain allowlists and IP blocklists if redirect following is strictly necessary.
3. Explicitly block network connections targeting private IP ranges (RFC 1918), loopback addresses (`127.0.0.0/8`), and cloud metadata endpoints (`169.254.169.254`).
4. Restrict the callback verification service to an isolated egress network environment with strict outbound firewall policies.
