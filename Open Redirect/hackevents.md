## Title
Open Redirect on HackerOne Events
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hackevents.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The endpoint accepts a destination through the `url` parameter. The website’s **Register** link uses this endpoint to navigate to an external registration address. By changing the parameter value, a user can instead be redirected to another external website. The demonstrated payload points to `https://evil.com`. When the crafted link is opened, the browser leaves the lab domain and navigates to that destination.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://hackevents.pwnedbox.site/`.
2. Locate the **Register** button on the home page and inspect its link. It points to the `/redirect` endpoint with a registration address in the `url` parameter.
3. Open the browser’s developer tools and select the **Network** tab.
4. Click **Register** and inspect the redirect request. The normal request returns a `302 Found` response.
5. Replace the destination with an external URL by opening the following link:

   ```text
   https://hackevents.pwnedbox.site/redirect?url=https://evil.com
   ```

6. Observe that the browser navigates to `evil.com`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the home page and the Register link pointing to the redirect endpoint.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/3c031687-9f64-4eba-8308-f256a6cec5c7" />

2. The second screenshot shows the normal redirect request and its `302 Found` response.

<img width="1920" height="974" alt="2" src="https://github.com/user-attachments/assets/6e9b7b90-69e0-4ff8-83e7-392d23fee985" />

3. The third screenshot shows the crafted redirect URL entered in the browser.

<img width="1920" height="966" alt="3" src="https://github.com/user-attachments/assets/5329609f-47a8-4e63-b367-885d67203dc9" />

4. The fourth screenshot shows the browser on the external `evil.com` page.

<img width="1918" height="968" alt="4" src="https://github.com/user-attachments/assets/2306b473-8278-4009-9e2c-fc2de49e9503" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can create a link that starts with the trusted lab domain but redirects users to an external website. Such a link could be used in phishing campaigns to make the initial address appear legitimate and lead users to a page that impersonates a trusted service or requests sensitive information.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Replace user-supplied destination URLs with server-side identifiers mapped to approved destinations.
2. If external redirects are required, parse the URL and allow only explicitly approved schemes and exact hostnames.
3. Reject destinations that do not match the allowlist and send users to a safe default page.
4. Test the validation against encoded URLs, protocol-relative URLs, and other alternate URL formats.
