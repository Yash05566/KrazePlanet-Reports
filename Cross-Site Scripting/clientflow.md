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

**Payload Used:**

```html
'"><script src=https://xss.report/c/yash0801></script>
```

## POC (Proof of Concept)

**Screenshot 1: Test Input in the Registration Name Field**

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/12b2508f-dd5c-4eb3-a1ef-d464cd024db1" />

**Screenshot 2: Account Creation and Stored Profile Name**

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/1fab5371-19ae-4e1e-9b14-0c034b18f4ea" />

**Screenshot 3: Test Values Entered in the Feedback Form**

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/2433c4e2-df2a-4fcd-a006-83f154f009aa" />

**Screenshot 4: Successful Feedback Submission**

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/334aa31b-3c0f-453c-927b-24af7cc5821d" />

**Screenshot 5: Administrative Authentication Page**

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/8d8bff8d-1b76-4119-a348-8ac32689bbd7" />

**Screenshot 6: Stored Feedback in the Administrative Detail View**

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/d69e94d5-bdeb-49d4-9007-9ea914a3d07a" />
<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/89250fb1-522d-442b-9473-3a9594f95df6" />

**Screenshot 7: Execution Verification Associated with the Feedback Page**

<img width="959" height="499" alt="image" src="https://github.com/user-attachments/assets/638746c7-405e-4217-a1fe-f19243fec127" />

**Screenshot 8: Redacted Execution Evidence and Page Context**

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/b7c27d98-924f-4506-ad01-ff65e8472b85" />

## Impact

- If execution is confirmed, injected JavaScript may run within an authenticated administrator's browser context.
- Unauthorized operations may become possible within the permissions of the affected session.
- Information accessible to scripts in the affected page may be exposed, depending on browser and application protections.

## Remediation

- Apply context-aware output encoding to all registration and feedback values, including administrative views. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate encoding and flags.
- Treat plain-text fields as text and use an allowlist-based HTML sanitizer only where rich HTML is intentionally supported.
- Avoid relying on blacklists of HTML tags or JavaScript function names as an XSS prevention mechanism.
- Deploy a restrictive Content Security Policy and consider a WAF as additional protection, not a substitute for fixing unsafe rendering.
