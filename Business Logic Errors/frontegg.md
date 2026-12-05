## Title
Bypassing the block of Security Domain Restriction and normally invite blocked domains with special characters “İ"
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://frontegg.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The invitation endpoint at `https://frontegg.pwnedbox.site/index.php?action=invite-users` can be bypassed using a Unicode variation of a blocked email domain. The organization’s policy states that invitations to `yopmail.com` are blocked.A direct invitation to `satya_victim@yopmail.com` was rejected. However, replacing the lowercase `i` in the domain with the visually similar uppercase dotted character `İ` resulted in an accepted invitation. The request specified the `Admin` role, and the application displayed an invitation and activation link for the modified address. Account activation or use of administrator privileges was not demonstrated.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://frontegg.pwnedbox.site` and sign in to an account permitted to invite users.
2. Open `https://frontegg.pwnedbox.site/index.php?action=invite` and note the policy blocking invitations to `yopmail.com`.
3. Attempt to invite `satya_victim@yopmail.com` with the Admin role. The server rejects the invitation because of the organization’s domain restriction.
4. Intercept a request to `POST /index.php?action=invite-users` in Burp Suite and use the following JSON body. The domain contains `İ` rather than the ordinary lowercase `i`:

   ```json
   {
     "emails": ["satya_victim@yopmaİl.com"],
     "role": "Admin"
   }
   ```

5. Forward the request. Observe that the response reports `ok: true`, provides an invitation ID, and sets `any_accepted` to `true`.
6. Return to the invitation page and check the webmail panel. The application shows an invitation sent to the modified address and displays an activation link.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the normal `yopmail.com` address being rejected by the domain policy.

<img width="1920" height="1021" alt="1" src="https://github.com/user-attachments/assets/76ed73ff-61c2-4fc5-a69c-72291ab2d205" />

2. The second screenshot shows the Unicode-modified address accepted by the invitation endpoint.

<img width="1920" height="1018" alt="2" src="https://github.com/user-attachments/assets/715188b0-7e8d-4ea1-8b37-5380d47edaf2" />

3. The third screenshot shows the policy notice, successful invitation message, and activation email.

<img width="1920" height="962" alt="3" src="https://github.com/user-attachments/assets/7609bcff-bfc3-4d90-9ed8-4807fc4532af" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A user with invitation privileges can bypass the configured domain restriction and create an invitation using a visually similar domain. The demonstrated request specified the Admin role, allowing an invitation with elevated access to be created despite the intended restriction.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Parse and normalize email domains consistently before applying invitation restrictions.
2. Apply a well-defined internationalized domain name policy and compare canonical domain representations.
3. Revalidate the recipient domain before invitation delivery and account activation.
4. Restrict assignment of privileged roles to users explicitly authorized to grant them.
5. Add tests for Unicode characters, case variations, and other domain representations.
