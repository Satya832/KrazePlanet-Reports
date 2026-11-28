## Title
Stored XSS - Bug Bounty Platform (HackerOne Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hackerone.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The vulnerability report **Title**, **Description**, and **Impact** fields accept HTML that executes JavaScript when the submitted report is opened.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://hackerone.pwnedbox.site/index.php?view=register and create a test account.
2. Sign in at https://hackerone.pwnedbox.site/index.php.
3. Click **Submit report** or visit https://hackerone.pwnedbox.site/index.php?view=submit.
4. Enter the following payload in **Title**:
   ```html
   s@t><img src=x onerror=alert("Title")>
   ```
5. Enter the following payload in **Description**:
   ```html
   s@t><img src=x onerror=alert("Description")>
   ```
6. Enter the following payload in **Impact**:
   ```html
   s@t><img src=x onerror=alert("Impact")>
   ```
7. Select a target program and severity, then click **Submit Report**.
8. Open the submitted report from the dashboard and observe the `Title`, `Description`, and `Impact` alerts.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the test account registration form.

<img width="1920" height="972" alt="1" src="https://github.com/user-attachments/assets/a525e3e3-b4ad-45ab-b03d-8bc7675ea693" />

2. The second screenshot shows the login form.

<img width="1920" height="966" alt="2" src="https://github.com/user-attachments/assets/d3756c15-af06-40d5-b71b-ce03d93029d3" />

3. The third screenshot shows the dashboard and **Submit report** button.

<img width="1920" height="966" alt="3" src="https://github.com/user-attachments/assets/04769ce8-ec8b-43e4-a69c-824c2153afb7" />

4. The fourth screenshot shows payloads entered in the report fields.

<img width="1920" height="975" alt="4" src="https://github.com/user-attachments/assets/63cb2c04-3762-42dd-9764-80240d3354ac" />

5. The fifth screenshot shows the submitted report on the dashboard.

<img width="1920" height="969" alt="5" src="https://github.com/user-attachments/assets/e1365cbf-ba04-4af6-afc8-848437113746" />

6. The sixth screenshot shows the `Title` alert when the report is opened.

<img width="1920" height="962" alt="6" src="https://github.com/user-attachments/assets/aca0dbf2-bd31-4fd4-8c9e-72ad5f64e6eb" />

7. The seventh screenshot shows the `Description` alert.

<img width="1920" height="973" alt="7" src="https://github.com/user-attachments/assets/86cc12a9-39cd-4531-abce-a0b8aeec905e" />

8. The eighth screenshot shows the `Impact` alert.

<img width="1920" height="974" alt="8" src="https://github.com/user-attachments/assets/a198030b-dd3e-41a7-92f9-cd994f110d11" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can submit a report containing JavaScript that executes when the affected report is opened.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Apply context-appropriate output encoding to report titles, descriptions, and impact fields.
2. Render report content as text when HTML formatting is not required.
3. If HTML is required, sanitize it using a trusted allowlist-based HTML sanitizer.
4. Implement a restrictive Content Security Policy as defense in depth.
