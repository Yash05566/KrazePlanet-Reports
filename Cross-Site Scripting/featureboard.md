## Title
Potential Blind Stored XSS in FeatureBoard Feature Requests

## Description

**Affected URL:** https://featureboard.pwnedbox.site/

FeatureBoard stores user-supplied feature titles, descriptions, and submitter names and displays them on the request page and administrative feedback inbox. If these values are rendered without context-appropriate output encoding, stored content may execute JavaScript in a reviewer’s browser. Administrative script execution must be confirmed independently before classifying the issue as confirmed Blind Stored XSS.

## Steps to Reproduce

1. Navigate to https://featureboard.pwnedbox.site/index.php.
2. Use a harmless, authorized proof-of-execution test in the **Feature title**, **What would you like to see?**, and **Your name** fields.
3. Select a category, enter a valid test email address, and click **Publish request**.
4. Open the published request and inspect the stored values.
5. Using an authorized lab account, access the administrative Feedback inbox and locate the request.
6. Record whether the harmless test executes in the administrative context.

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert independently verified, harmless test payload here. -->

**Screenshot 1: Test Input Added to Feature Request Fields**



**Screenshot 2: Published Request and Submitter Details**



**Screenshot 3: Administrative Authentication Screen**



**Screenshot 4: Stored Request Displayed in the Feedback Inbox**



**Screenshot 5: Administrative Context Execution Evidence**



**Screenshot 6: Additional Proof-of-Execution Details**



## Impact

If JavaScript execution is confirmed:

- Information accessible to scripts on the administrative page could be exposed.
- Injected JavaScript could execute within an authenticated administrator’s browser.
- Unauthorized operations may be possible within the affected user's permissions, depending on existing security controls.

## Remediation

- Apply context-aware output encoding to all user-controlled feature request values. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate flags and UTF-8 encoding.
- Validate input and use an allowlist-based HTML sanitizer where rich text is intentionally supported.
- Avoid relying on blacklists of HTML tags or JavaScript methods, as these do not reliably prevent XSS.
- Deploy a restrictive Content Security Policy and use a WAF as supplementary protection rather than a replacement for secure rendering.
