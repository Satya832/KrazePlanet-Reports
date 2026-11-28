## Title
Stored XSS - Support Center (DigitalOcean Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://digitalocean.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The support ticket subject and description fields accept HTML that executes JavaScript when the submitted ticket is rendered on the **Support Tickets** page.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://digitalocean.pwnedbox.site/index.php?view=register and create a test account.
2. Sign in at https://digitalocean.pwnedbox.site/index.php.
3. Click **Create a ticket** or visit https://digitalocean.pwnedbox.site/index.php?view=create.
4. Enter the following payload in **Subject**:
   ```html
   s@t><img src=x onerror=alert("Subject")>
   ```
5. Enter the following payload in **Description**:
   ```html
   s@t><img src=x onerror=alert("Description")>
   ```
6. Click **Submit Support Case**.
7. Open **Support Center** and observe the `Description` and `Subject` alerts when the ticket list is rendered.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the test account registration form.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/028589e0-a49c-4f28-ba01-8d5a50f07583" />

2. The second screenshot shows the login form.

<img width="1920" height="971" alt="2" src="https://github.com/user-attachments/assets/b55e8f8c-a6b6-40ac-8047-43afc645e3e7" />

3. The third screenshot shows the signed-in support page and **Create a ticket** button.

<img width="1920" height="972" alt="3" src="https://github.com/user-attachments/assets/d6abea03-55a0-4300-b9ac-3dd7c8cd653d" />

4. The fourth screenshot shows the payloads entered in the ticket subject and description.

<img width="1920" height="968" alt="4" src="https://github.com/user-attachments/assets/68602f18-5022-4230-9086-fbf1dbe56409" />

5. The fifth screenshot shows the successful ticket creation message.

<img width="1920" height="968" alt="5" src="https://github.com/user-attachments/assets/817cf14e-164c-4046-ad67-160b40ed50af" />

6. The sixth screenshot shows the `Description` alert on the ticket list.

<img width="1917" height="968" alt="6" src="https://github.com/user-attachments/assets/a088c697-6fde-44b7-97a2-7b3065dd47f8" />

7. The seventh screenshot shows the `Subject` alert on the ticket list.

<img width="1920" height="965" alt="7" src="https://github.com/user-attachments/assets/23391e80-2bf2-4501-a944-0de1a1897d5f" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can submit a support ticket containing JavaScript that executes when the affected ticket is displayed.

## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Apply context-appropriate output encoding to ticket subjects and descriptions.
2. Render ticket content as text when HTML formatting is not required.
3. If HTML is required, sanitize it using a trusted allowlist-based HTML sanitizer.
4. Implement a restrictive Content Security Policy as defense in depth.
