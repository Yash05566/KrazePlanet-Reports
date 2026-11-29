## Title

Blind Stored XSS in ClientFlow Account and Feedback Workflows

## Description

**Affected URL:** https://clientflow.pwnedbox.site/

ClientFlow stores user-supplied values from the registration Full name field and the feedback form's Name and Your feedback fields. The supplied report indicates that stored feedback may be rendered without appropriate output encoding in the administrative interface.

The reported callback suggests JavaScript execution in the administrative feedback page. Registration-field storage alone does not establish administrative execution and should be verified separately.

## Steps to Reproduce

1. Open https://clientflow.pwnedbox.site/register.php in the authorized lab.
2. Enter the verified test input in the Full name field and complete registration with test account details.
3. Inspect the resulting account page for the stored name.
4. Navigate to https://clientflow.pwnedbox.site/feedback.php.
5. Submit a test feedback entry using the Name and Your feedback fields.
6. Review the submitted entry using the authorized administrative test account.
7. Record whether the stored input is rendered safely and verify any execution evidence using a harmless test marker.

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert independently verified, harmless proof-of-execution payload here. -->

**Screenshot 1: Test Input in the Registration Name Field**



**Screenshot 2: Account Creation and Stored Profile Name**



**Screenshot 3: Test Values Entered in the Feedback Form**



**Screenshot 4: Successful Feedback Submission**



**Screenshot 5: Administrative Authentication Page**



**Screenshot 6: Stored Feedback in the Administrative Detail View**



**Screenshot 7: Execution Verification Associated with the Feedback Page**



**Screenshot 8: Redacted Execution Evidence and Page Context**



## Impact

- If execution is confirmed, injected JavaScript may run within an authenticated administrator's browser context.
- Unauthorized operations may become possible within the permissions of the affected session.
- Information accessible to scripts in the affected page may be exposed, depending on browser and application protections.

## Remediation

- Apply context-aware output encoding to all registration and feedback values, including administrative views. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate encoding and flags.
- Treat plain-text fields as text and use an allowlist-based HTML sanitizer only where rich HTML is intentionally supported.
- Avoid relying on blacklists of HTML tags or JavaScript function names as an XSS prevention mechanism.
- Deploy a restrictive Content Security Policy and consider a WAF as additional protection, not a substitute for fixing unsafe rendering.
