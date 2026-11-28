## Title
Stored XSS - Events & Polls Activity Center
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://articles.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The community event title and description fields accept HTML that executes JavaScript when the published event is rendered in the **Scheduled Events** section.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://articles.pwnedbox.site/index.php?view=register and create a test account.
2. Sign in at https://articles.pwnedbox.site/index.php.
3. Under **Create Community Event**, enter the following payload in **Event Title**:
   ```html
   s@t><img src=x onerror=alert("Title")>
   ```
4. Enter an event date and time, and place the following payload in **Event Description**:
   ```html
   s@t><img src=x onerror=alert("Description")>
   ```
5. Click **Publish Event**.
6. Observe the `Title` and `Description` alerts as the published event is rendered.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the test account registration form.

<img width="1919" height="970" alt="1" src="https://github.com/user-attachments/assets/3e3d77bb-1d48-40ee-8e59-68b70eba40ef" />

2. The second screenshot shows the login form.

<img width="1920" height="967" alt="2" src="https://github.com/user-attachments/assets/f4d2f9d2-a7e9-4a55-af21-2ef173b55a4e" />

3. The third screenshot shows payloads entered in the event fields.

<img width="1920" height="973" alt="3" src="https://github.com/user-attachments/assets/68b3035d-090c-4793-bc5b-82fa4fc93d35" />

4. The fourth screenshot shows the `Title` alert after the event is published.

<img width="1919" height="974" alt="4" src="https://github.com/user-attachments/assets/17710a12-b190-4e60-a579-f2733386cd3f" />

5. The fifth screenshot shows the `Description` alert.

<img width="1920" height="970" alt="5" src="https://github.com/user-attachments/assets/b07c3090-f331-427d-b30b-b56c38cca360" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can publish an event containing JavaScript that executes when the affected event is displayed to users.

## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Apply context-appropriate output encoding to event titles and descriptions.
2. Render event content as text when HTML formatting is not required.
3. If HTML is required, sanitize it using a trusted allowlist-based HTML sanitizer.
4. Implement a restrictive Content Security Policy as defense in depth.
