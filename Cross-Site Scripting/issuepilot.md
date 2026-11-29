## Title
Blind Stored XSS in IssuePilot Bug Reports

## Description
**Affected URL:** https://issuepilot.pwnedbox.site/

IssuePilot stores user-supplied bug report content and renders it in the administrative interface without adequate output encoding. The reported test demonstrated JavaScript execution through an external callback when a stored report was viewed by an authorized administrative test account.

The vulnerability is classified as Blind Stored XSS because execution occurs in a different browser context from the original submission.

## Steps to Reproduce
1. Navigate to https://issuepilot.pwnedbox.site/submit.php.
2. Submit a test report containing the authorized lab XSS test input in the Bug Title, Description, and Steps to Reproduce fields.
3. Complete the required fields and confirm successful submission.
4. Access the administrative interface using an authorized test account.
5. View the submitted report and verify the reported callback evidence.

## POC (Proof of Concept)

**Callback identifier:** `yash0801`

**Payload Used:**

```html
<!-- Insert your authorized lab test payload here -->
```

### Screenshot 1 – Test Input in Primary Bug Report Fields



### Screenshot 2 – Test Input in Additional Report Fields



### Screenshot 3 – Successful Bug Report Submission



### Screenshot 4 – Administrative Test Account Login



### Screenshot 5 – Stored Report Viewed in the Administration Panel



### Screenshot 6 – Callback Activity for the IssuePilot Report



### Screenshot 7 – Recorded DOM and Browser Storage Evidence



## Impact
- Injected JavaScript may execute within an authenticated administrator's browser context.
- Information available to the affected page, including accessible browser storage or session-related data, could be exposed.
- Unauthorized operations may be possible within the administrator's existing permissions, depending on application safeguards.

## Remediation
- Apply context-aware output encoding to every user-controlled report field. In PHP, use `htmlspecialchars()` for appropriate HTML text and quoted attribute contexts.
- Treat report content as plain text, or apply a strict allowlist HTML sanitizer if rich text is required.
- Prevent unsafe script execution through secure rendering practices rather than relying on blacklists of JavaScript methods such as `alert()`, `confirm()`, or `prompt()`.
- Use a WAF such as Cloudflare and a restrictive Content Security Policy as additional defensive layers, not substitutes for correcting the underlying vulnerability.
