## Title
Open Redirect in the Path of Vend VDP
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://vendhq.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A crafted URL containing a double-slash path followed by an external domain causes the browser to navigate away from the lab site. In the demonstrated example, the initial URL begins with the legitimate `vendhq.pwnedbox.site` domain, but the browser ultimately reaches `evil.com`. The external destination is placed in the URL path rather than in a named query parameter. This allows a link that appears to belong to the lab domain to lead users to a different website.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Open a browser and visit the lab at `https://vendhq.pwnedbox.site/`.
2. Enter the following crafted URL in the address bar:

   ```text
   https://vendhq.pwnedbox.site//evil.com
   ```

3. Press **Enter** to navigate to the crafted address.
4. Observe that the browser is redirected away from the lab domain.
5. Check the address bar and confirm that the final destination is `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the crafted double-slash URL entered in the browser.

![Uploading 1.png…]()

2. The second screenshot shows the browser displaying the external `evil.com` page.

<img width="1920" height="972" alt="2" src="https://github.com/user-attachments/assets/64395963-6f5a-4761-81ea-7c949936a105" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can distribute a link that begins with the trusted application domain but redirects users to an external website. This can make the initial link appear credible and facilitate phishing by directing users to a page that impersonates a legitimate service or requests sensitive information.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Review redirect handling for paths beginning with multiple slashes.
2. Ensure redirects resolve only to approved internal paths or explicitly allowed destinations.
3. Reject protocol-relative destinations and other path formats that could resolve to an external host.
4. Normalize and validate paths before constructing a redirect.
5. Add tests for double slashes, encoded characters, and other alternate URL formats.
