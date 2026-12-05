## Title
Business Logic Bypass Allows Setting “Read Access" Role Without Pro Plan Subscription
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://lovable.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The project invitation endpoint at `https://lovable.pwnedbox.site/index.php?action=magic-codes&project_id=11` accepts a client-supplied access level without enforcing the subscription restriction shown in the interface.The project sharing menu labels **View access** as a Pro feature. By intercepting a request to create an edit-access invitation and changing `access_level` from `write` to `read`, the project owner generated a view-access invitation. A second account joined the project as a viewer, despite the option being presented as requiring Pro.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://lovable.pwnedbox.site` and register two accounts, such as `owner@gmail.com` and `shared@gmail.com`.
2. Sign in as the owner and create a project by remixing a template. Open the project and its **Share project** panel.
3. Observe that the invite-link menu offers **Edit access**, while **View access** is labeled as a Pro feature.
4. Enable interception in Burp Suite and select **Edit access**. Intercept the `POST` request to `index.php?action=magic-codes&project_id=11`, using the ID of your own project.
5. Change the JSON body from:

   ```json
   {"access_level":"write"}
   ```

   to:

   ```json
   {"access_level":"read"}
   ```

6. Forward the request. The response returns a magic code with `access_level` set to `read`.
7. Copy the resulting invitation link and open it while signed in as the second account.
8. Observe that the shared account can open the project with a **View only** label. In the owner’s sharing panel, the account appears with the **Viewer** role.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the owner and shared-account registration forms.

<img width="1920" height="965" alt="1" src="https://github.com/user-attachments/assets/b03658d4-7a66-4fc8-ae30-8972a9064f81" />

2. The second screenshot shows the owner creating a project from a template.

<img width="1920" height="965" alt="2" src="https://github.com/user-attachments/assets/b69f2529-fbfa-4df4-a6c2-9e331723d783" />

3. The third screenshot shows the sharing options, including Pro-labeled View access.

<img width="1920" height="970" alt="3" src="https://github.com/user-attachments/assets/a3671bed-6062-43c2-8e22-b02ddfcd92ca" />

4. The fourth screenshot shows the intercepted request with write access.

<img width="1920" height="1024" alt="4" src="https://github.com/user-attachments/assets/32809466-0a45-4240-a987-d576fa535fdd" />

5. The fifth screenshot shows the modified read-access request and successful response.

<img width="1920" height="1021" alt="5" src="https://github.com/user-attachments/assets/4eb52ee8-49a7-46f1-9d04-5131089477a2" />

6. The sixth screenshot shows the generated view-access invitation link.

<img width="1920" height="966" alt="6" src="https://github.com/user-attachments/assets/8c694465-74ad-4295-9aa6-a6c1dbb93a51" />

7. The seventh screenshot shows the shared account viewing the project in read-only mode.

<img width="1920" height="971" alt="7" src="https://github.com/user-attachments/assets/c95a9a83-5429-4c7b-b606-3eaec3d1e0ff" />

8. The eighth screenshot shows the shared account listed as a Viewer.

<img width="1920" height="967" alt="8" src="https://github.com/user-attachments/assets/1d2d64d0-9d52-490c-9a33-13018f098364" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A project owner can enable and use the view-only sharing feature without the Pro subscription indicated by the interface. This bypasses the intended subscription-based restriction and may result in loss of revenue from that feature.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce subscription entitlements on the server when creating invitation codes.
2. Reject `read` access requests when the project owner’s plan does not permit view-only sharing.
3. Validate invitation permissions again when a code is redeemed.
4. Keep client-side controls consistent with server-side authorization rules.
5. Add tests for direct and modified requests targeting subscription-restricted access levels.
