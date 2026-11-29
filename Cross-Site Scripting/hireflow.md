## Title
Blind Stored XSS in HireFlow Job Applications

## Description
**Affected URL:** https://hireflow.pwnedbox.site/

HireFlow's recruitment form accepts user-controlled content in First Name, Last Name, Phone, Current Location, Experience, Notice Period, and Cover Letter. Submitted applications are retained and displayed in the administrative dashboard. The supplied test description indicates that a callback originated from the administrative page, suggesting stored JavaScript execution in the review context. Independently verify this result before submission.

## Steps to Reproduce
1. Navigate to https://hireflow.pwnedbox.site/apply.php?job=1.
2. Use a harmless proof-of-execution marker in the applicant-controlled fields within the authorized lab.
3. Complete and submit the application.
4. Verify that the application confirmation page appears.
5. Using an authorized test account, review the submitted application in the administrative dashboard.
6. Confirm whether the stored content executes in the review context using non-sensitive test evidence.

**Administrative URL:** https://hireflow.pwnedbox.site/admin/index.php

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert your independently verified test payload here. -->

**Screenshot 1: Test Input in Applicant Information Fields**


**Screenshot 2: Completed Application Form Before Submission**


**Screenshot 3: Successful Application Receipt**


**Screenshot 4: Administrative Authentication Page**


**Screenshot 5: Stored Application in the Recruitment Dashboard**


**Screenshot 6: Proof of Execution Associated with the Administrative Page**


**Screenshot 7: Non-sensitive Browser Evidence Confirming Execution**


## Impact
- Unauthorized operations may be possible within the privileges of the affected administrator, depending on application safeguards.
- Stored JavaScript may execute in an authenticated administrative browser context.
- Information accessible to scripts on the affected page could potentially be exposed.

## Remediation
- Apply context-aware output encoding to all applicant-controlled values. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate flags and UTF-8 encoding.
- Treat application fields as plain text and use allowlist-based sanitization wherever rich HTML is explicitly supported.
- Avoid relying on blocked tag names or JavaScript function names as the primary XSS defense.
- Use a restrictive Content Security Policy and consider a WAF such as Cloudflare as additional protection, not as a replacement for secure rendering.
