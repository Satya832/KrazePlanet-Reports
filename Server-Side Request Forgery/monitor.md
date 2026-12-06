## Title
Website Checker with IP Blacklist
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://monitor.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the campaign link scanning feature of MailFlow at `https://monitor.pwnedbox.site/`. The application accepts arbitrary user-supplied URLs via the "Add & Scan Link" input field and performs server-side HTTP GET requests to inspect target web pages. Although the service applies a blacklist filter against standard loopback IP addresses (e.g., `127.0.0.1`), it fetches arbitrary external domains and renders the complete HTTP response body directly to the user. This functionality can be abused to force the server into interacting with unintended destinations or to bypass blacklist controls using techniques such as DNS rebinding.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the MailFlow Campaigns dashboard at `https://monitor.pwnedbox.site/`.
2. Locate the "Add & Scan Link" input form at the bottom of the page.
3. Input an external domain (e.g., `http://attacker.com`) into the URL field.
4. Click the "Scan Link" button to initiate the backend URL scan.
5. Observe the "Scan Result" container displaying the fetched HTTP status (200 OK) and the full raw HTML response body returned by the remote server.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Campaign link scanner successfully fetching external content from `http://attacker.com` and rendering the response:  

<img width="1920" height="962" alt="1" src="https://github.com/user-attachments/assets/7d2e108e-e8df-44a4-9e98-ad616fe7be9a" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this SSRF vulnerability to use the application server as a proxy to perform unauthorized outbound requests and map external network services. Furthermore, because internal destination controls rely solely on blacklisting direct IP inputs, attackers can leverage bypass techniques such as DNS rebinding or redirect chains to target internal network services, probe private administrative interfaces, and access cloud metadata endpoints (e.g., `169.254.169.254`).
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Implement post-DNS resolution IP validation to ensure that resolved addresses do not belong to loopback (`127.0.0.0/8`), private subnets (RFC 1918), or link-local ranges (`169.254.169.254`).
2. Protect against DNS rebinding attacks by verifying the resolved IP address immediately before opening the network connection.
3. Avoid returning raw external HTTP response bodies directly to the client interface.
4. Deploy the link scanning service within an isolated egress network environment with restrictive outbound firewall filtering.
