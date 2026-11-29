## Title
Blind Stored XSS in PartnerHub Application Review

## Description
**Affected URL:** https://partnerhub.pwnedbox.site/

The PartnerHub application form stores user-supplied company, contact, and partnership information. According to the reported test, these values are rendered without adequate output encoding in the administrative review interface, allowing JavaScript to execute in the reviewer's browser. The reported external callback indicates a Blind Stored XSS vulnerability.

## Steps to Reproduce

1. Navigate to https://partnerhub.pwnedbox.site/apply.php.
2. Enter an authorized, non-data-collecting XSS test payload into the relevant application fields.
3. Complete the required information and submit the application.
4. Review the application confirmation page.
5. Sign in using the authorized lab administrator account.
6. Open the submitted application and inspect the rendered values.
7. Verify the proof of script execution in the administrative context.

## POC (Proof of Concept)

**Payload Used:**

```html
<!-- Insert independently verified test payload here -->
```

**Screenshot 1: Test Input in Company and Contact Information Fields**


**Screenshot 2: Partnership Details Containing Test Input**


**Screenshot 3: Successful Partner Application Submission**


**Screenshot 4: Administrative Authentication Interface**


**Screenshot 5: Stored Application Content in the Review Dashboard**


**Screenshot 6: Execution Confirmation Associated with the Administrative Page**


**Screenshot 7: Callback Evidence Confirming the Affected Browser Context**


## Impact

- Information accessible to scripts in the administrative page may be exposed.
- Injected JavaScript may execute within an authenticated administrator's browser context.
- Unauthorized operations may be possible depending on the administrator's permissions and existing security controls.

## Remediation

- Apply context-aware output encoding to all user-controlled values. For PHP HTML text and quoted attributes, use `htmlspecialchars()` with appropriate flags and UTF-8 encoding.
- Treat application fields as plain text and validate their expected formats. Where HTML is necessary, use an allowlist-based HTML sanitizer.
- Prevent executable markup and unsafe event handlers through safe rendering practices rather than blacklisting JavaScript function names.
- Deploy a restrictive Content Security Policy and consider WAF protections as additional defensive layers, not replacements for secure output handling.
