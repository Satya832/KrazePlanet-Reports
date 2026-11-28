## Title
Stored XSS - Product Reviews (Flipkart Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://members.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The product review functionality renders submitted review comments as HTML, allowing an injected image error handler to execute JavaScript. The proof of concept shows a `Review` alert after the review is submitted.
A payload was also entered in the **Headline / Short Title** field, but the screenshots do not demonstrate its execution.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit https://members.pwnedbox.site/index.php?view=register and create a test account.
2. Sign in at https://members.pwnedbox.site/index.php.
3. Open the product at https://members.pwnedbox.site/index.php?product_id=1.
4. Select a star rating and enter the following payload in **Detailed Review Comments**:
   ```html
   <img src=x onerror=alert("Review")>
   ```
5. Enter a headline and click **Submit Product Review**.
6. Observe the alert displaying `Review` after the review is submitted.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the test account registration form.

<img width="1920" height="972" alt="1" src="https://github.com/user-attachments/assets/47b48db6-3568-46ef-9600-7f57ec426f63" />

2. The second screenshot shows the test account login form.

<img width="1920" height="966" alt="2" src="https://github.com/user-attachments/assets/f33bd479-695e-4d58-a1de-a7faadbefc52" />

3. The third screenshot shows the signed-in account and selected product.

<img width="1920" height="971" alt="3" src="https://github.com/user-attachments/assets/906cf6a2-5391-4eda-a956-a7ed6fa3c821" />

4. The fourth screenshot shows payloads entered in the review headline and comments.

<img width="1920" height="966" alt="4" src="https://github.com/user-attachments/assets/16d647f7-c98c-4bc1-823a-9092f8ea98ba" />

5. The fifth screenshot shows the `Review` alert and successful submission message.

<img width="1920" height="970" alt="5" src="https://github.com/user-attachments/assets/3738bd12-c11d-4689-b104-308466460a76" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
Because the malicious script is persistently stored on the server, the injected JavaScript executes automatically in the browser of any user (including other customers and administrators) who views the affected product page.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Apply context-appropriate output encoding to review headlines and comments.
2. Use safe rendering APIs such as `textContent` when HTML formatting is not required.
3. If HTML formatting is required, sanitize review content using a trusted allowlist-based HTML sanitizer.
4. Implement a restrictive Content Security Policy as defense in depth.
