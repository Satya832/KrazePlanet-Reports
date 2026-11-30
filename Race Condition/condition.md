## Title
Omise - Race Condition in Team Member Invitations
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://condition.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application normally checks whether an email address has already been invited. However, concurrent invitation requests for the same address can create multiple pending invitations before the duplicate check prevents further submissions. In the demonstrated test, 23 copies of an invitation request were sent in parallel. The Team & Access page subsequently displayed multiple pending invitations for the same email address and role. One captured response redirected to an `already_invited` error, while duplicate entries were nevertheless created.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://condition.pwnedbox.site/` and access **Team & Access** with a test account that can invite team members.
2. Prepare an invitation for an email address that has not already been invited, selecting the **Technical** role.
3. Capture the invitation request with Burp Suite and send it to Repeater. The relevant request format is:

   ```http
   POST /team/memberships.php HTTP/2
   Host: condition.pwnedbox.site
   Cookie: PHPSESSID=<your-session-cookie>
   Content-Type: application/x-www-form-urlencoded

   authenticity_token=<your-token>&email=satya2%40gmail.com&membership%5Badmin%5D=0&membership%5Btechnical%5D=0&membership%5Btechnical%5D=1&commit=Send+invitation
   ```

4. Add 23 copies of the request to a Repeater group, retaining the same session cookie and authenticity token.
5. Select **Send group (parallel)** to submit the requests concurrently.
6. Return to the **Team & Access** page and refresh it.
7. Observe multiple pending invitation entries for the same email address.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the parallel invitation request group and an `already_invited` response.

<img width="1920" height="1022" alt="1" src="https://github.com/user-attachments/assets/317bd03e-be0b-4ceb-bd24-38ffa7ee5dc3" />

2. The second screenshot shows multiple pending invitations for the same email address and Technical role.

<img width="1920" height="966" alt="2" src="https://github.com/user-attachments/assets/995014a6-8aec-416a-a7d1-c016eec8834a" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An authorized user can create duplicate pending invitations despite the application’s duplicate-invitation check. This can clutter team membership records, increase administrative cleanup, and cause repeated invitation processing for the same recipient.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce invitation uniqueness atomically for each team and normalized email address.
2. Use a database uniqueness constraint to prevent duplicate pending invitations.
3. Perform the duplicate check and invitation creation within an appropriate transaction.
4. Make invitation creation idempotent so repeated requests do not create additional records.
