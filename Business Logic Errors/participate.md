## Title
2FA disabled External user can participate in 2FA enabled program's report
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://participate.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The program states that 2FA is required to submit reports. In the demonstrated workflow, `alice`, who had 2FA enabled, submitted a report naming `mallory` as a collaborator. The application created the invitation even though `mallory` had 2FA disabled. After the invitation was accepted, `mallory` could view the report, and the page showed the bounty as split between the reporter and collaborator.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://participate.pwnedbox.site` and sign in as `alice`, with 2FA enabled.
2. Open the Nimbus Cloud report form at `https://participate.pwnedbox.site/index.php?action=submit-report&slug=nimbus-cloud`. Note the notice that the program requires 2FA to submit reports.
3. Enter a report title and vulnerability details, select a severity, and enter `mallory` in the **Collaborators** field.
4. Submit the report. The relevant form field sent in the request is:

   ```text
   collaborators=mallory
   ```

5. Open the created report. Observe that `mallory` is listed as a pending collaborator and marked **2FA off**.
6. Sign in as `mallory`, accept the collaboration invitation, and open the report.
7. Observe that `mallory` can view the report with 2FA still disabled. The collaborator status is **Accepted**, and the bounty is shown as split between the reporter and one collaborator.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows `alice` submitting a report with `mallory` as a collaborator.

<img width="1920" height="962" alt="1" src="https://github.com/user-attachments/assets/0c2ad3ab-2f67-4133-b59d-c74ee90532fb" />

2. The second screenshot shows the submission request and redirect to the created report.

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/b70e4c4d-f3b8-46c2-aa97-305d7541b355" />

3. The third screenshot shows `mallory` as a pending collaborator with 2FA disabled.

<img width="1920" height="967" alt="3" src="https://github.com/user-attachments/assets/ea427aa2-7594-48aa-8964-9826007b77af" />

4. The fourth screenshot shows `mallory` accessing the report after accepting the invitation, with 2FA still disabled.

<img width="1920" height="970" alt="4" src="https://github.com/user-attachments/assets/07497a89-2553-49ac-890b-2fbb86adb1fe" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
An account without 2FA can join and view a report in a program that requires 2FA for report submission. The account is also recorded as an accepted collaborator eligible to share the report’s bounty, weakening the intended protection around participation in the program.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce program 2FA requirements for collaborators as well as report submitters.
2. Check each collaborator’s 2FA status on the server before creating or accepting an invitation.
3. Recheck eligibility when a collaborator accesses a protected report or when their 2FA status changes.
4. Inform users that collaborators must enable 2FA before joining a protected program report.
5. Add tests for inviting, accepting, and accessing reports with 2FA disabled.
