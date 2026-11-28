## Title
Stored XSS - Video Streaming Service (Netflix Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://netflix.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A stored cross-site scripting (XSS) vulnerability exists in the **Share Your Thoughts & Reactions** field. JavaScript submitted in a reaction executes when the reaction is displayed on the movie page.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://netflix.pwnedbox.site/ and create an account.
2. Sign in and click **Watch & Review** on the Inception movie.
3. Select a mood and rating.
4. Enter the following payload in **Share Your Thoughts & Reactions**:

   ```html
   s@t><img src=x onerror=alert("Reactions")>
   ```

5. Click **Post Reaction & Feeling**.
6. Observe the `Reactions` alert when the submitted reaction is displayed.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Account registration form on the lab website.

<img width="1920" height="968" alt="1" src="https://github.com/user-attachments/assets/1dedeb44-a914-4215-9327-d779aa31cbfd" />

2. Signed-in homepage with the **Watch & Review** button.

<img width="1920" height="969" alt="2" src="https://github.com/user-attachments/assets/b6fad234-c3cb-4eb3-90a0-1de756a3dcde" />

3. Payload entered in the movie reaction field.

<img width="1920" height="971" alt="3" src="https://github.com/user-attachments/assets/4db3c2df-418b-4d97-9e14-ee71bf4b0ef4" />

4. JavaScript alert displayed after the reaction is posted.

<img width="1920" height="970" alt="4" src="https://github.com/user-attachments/assets/bfbf3c6f-7b03-4498-a5b9-43e2360877b4" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An attacker can submit a reaction containing JavaScript that executes in the browser of a user viewing the affected movie page.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Apply context-aware output encoding to reaction text before displaying it.
2. Avoid rendering user-supplied content as HTML; use safe text-rendering methods.
3. Implement a restrictive Content Security Policy as an additional layer of protection.
