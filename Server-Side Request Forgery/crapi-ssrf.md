## Title
crAPI - SSRF: Contact Mechanic mechanic_api Fetches Any URL
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://crapi-ssrf.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Server-Side Request Forgery (SSRF) vulnerability was identified in the mechanic dispatch functionality at `https://crapi-ssrf.pwnedbox.site/`. The application accepts a user-defined URL in the "Mechanic API" input field and initiates an HTTP request directly from the backend server without verifying if the target host points to a loopback or internal private address. Consequently, an attacker can input arbitrary local addresses, such as `127.0.0.1`, forcing the server to query internal-only services. The application reflects the fetched internal response body and sensitive data directly back into the user interface, confirming successful exploitation.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Navigate to the mechanic contact interface at `https://crapi-ssrf.pwnedbox.site/`.
2. Select any mechanic and fill out the VIN and Problem details fields.
3. Input an internal loopback URL into the "Mechanic API" field: `http://127.0.0.1/workshop/api/mechanic/receive_report`.
4. Click the "Contact Mechanic" button to execute the request.
5. Review the rendered response container below to view the retrieved internal service data and restricted flag.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Internal loopback target submitted via the Mechanic API field, successfully fetching restricted internal service data:

<img width="1920" height="962" alt="1" src="https://github.com/user-attachments/assets/f7907ea9-94e1-4787-8550-e9f671fa05b7" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can exploit this vulnerability to force the server into communicating with internal, non-public network services and local loopback ports that are shielded from external access by firewalls. This allows unauthorized interaction with private microservices, internal administrative interfaces, and unauthenticated endpoints. Additionally, attackers can leverage this primitive to conduct internal network mapping or target cloud metadata endpoints (`169.254.169.254`) to exfiltrate sensitive cloud credentials.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Remove direct user control over destination API URLs and rely on predefined internal route mappings or identifiers.
2. Implement strict server-side IP validation to reject requests directed to loopback addresses (`127.0.0.0/8`), private subnets (RFC 1918), and link-local services (`169.254.169.254`).
3. Enforce a strict allowlist of permitted external hostnames if communication with external partner APIs is necessary.
4. Avoid returning raw backend API responses or internal service data directly to the client interface.
