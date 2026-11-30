## Title
Dust - Race Condition in Folder Creation (Folder Limit Bypass)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://duststaff.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Engineering Space displays a limit of 10 folders, and the creation form states that folder names must be unique. Sending identical folder creation requests in parallel bypasses both restrictions. In the demonstrated test, the space initially contained **9 / 10 folders**. After 13 concurrent requests to create a folder named `satya`, the space displayed **19 / 10 folders**, including multiple folders with the same name. A successful API response also reported a folder count exceeding the limit.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit `https://duststaff.pwnedbox.site/` and sign in to a test account with access to the Engineering Space.
2. Open **Knowledge → Engineering Space → Folders** and confirm that the space contains **9 / 10 folders**.
3. Click **Add folder** and enter `satya` as the name and `Race Condition` as the description.
4. Capture the save request using Burp Suite and send it to Repeater. The relevant request is:

   ```http
   POST /api/folders.php HTTP/2
   Host: duststaff.pwnedbox.site
   Cookie: PHPSESSID=<your-session-cookie>
   Content-Type: application/json

   {"name":"satya","description":"Race Condition","space_id":4}
   ```

5. Add 13 copies of the request to a Repeater group, retaining the same session cookie and request body.
6. Select **Send group (parallel)** to submit the requests concurrently.
7. Inspect the responses for successful folder creation, then refresh the folder list.
8. Observe that the folder count exceeds 10 and that multiple folders share the name `satya`.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the initial **9 / 10** folder count.

<img width="1908" height="968" alt="1" src="https://github.com/user-attachments/assets/5eebbe92-be39-44ec-8b84-7683d314e8da" />

2. The second screenshot shows the folder creation form.

<img width="1920" height="966" alt="2" src="https://github.com/user-attachments/assets/fe639d6e-b67c-4d4d-99ea-e0fb3bff7c9b" />

3. The third screenshot shows 13 parallel requests and a successful response reporting 14 folders.

<img width="1920" height="1018" alt="3" src="https://github.com/user-attachments/assets/37e567f2-e1a2-4b8d-aa4c-f8fd68e8da21" />

4. The fourth screenshot shows **19 / 10 folders** and multiple folders named `satya`.

<img width="1920" height="970" alt="4" src="https://github.com/user-attachments/assets/f6e6c6a9-e8e6-4733-ad95-ad33000b6d9f" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An authorized user can create folders beyond the space’s configured limit and bypass the unique-name rule. This undermines quota enforcement and creates duplicate entries that can confuse users and require administrative cleanup.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce the folder limit atomically with folder creation.
2. Use a database uniqueness constraint for folder names within each space.
3. Use transactions and appropriate locking or conditional updates to prevent concurrent requests from bypassing quota checks.
4. Reject folder creation when the limit has been reached or the name already exists.
