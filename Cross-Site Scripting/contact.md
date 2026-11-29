## Title
Blind Stored XSS in ZAP-Hosting Support Tickets

## Description
**Affected URL:** https://contact.pwnedbox.site/

The support ticket functionality accepts user-controlled values through the Name, Subject, and Message fields. These values are stored and subsequently rendered in the administrative ticket interface. Insufficient output encoding may allow stored content to execute as JavaScript in the browser of a ticket reviewer.

The supplied report describes an external callback associated with the administrative page. Independent reproduction is required to confirm the finding.

## Steps to Reproduce
1. Navigate to https://contact.pwnedbox.site/.
2. Open the **Create ticket via mail** form.
3. Enter the authorized test payload in the Name, Subject, and Message fields.
4. Complete the email field and CAPTCHA, then submit the ticket.
5. Using the authorized lab account, review the submitted ticket in the administrative interface.
6. Verify whether the stored input executes using non-sensitive proof-of-execution evidence.

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert your independently verified test payload here. -->

**Screenshot 1: Test Input Entered in the Support Ticket Form**


**Screenshot 2: Administrative Authentication Interface**


**Screenshot 3: Stored Support Request in the Admin Panel**


**Screenshot 4: Callback Activity Associated with the Affected Page**


**Screenshot 5: Callback Evidence Confirming the Execution Context**


## Impact
- Depending on application permissions, injected scripts could initiate unauthorized actions within an authenticated administrative session.
- Information accessible to JavaScript in the affected page may be exposed.
- Successful exploitation could allow arbitrary JavaScript execution in the ticket reviewer's browser.

## Remediation
- Apply context-aware output encoding to all ticket fields before rendering them. For PHP HTML text and quoted attribute contexts, use `htmlspecialchars()` with appropriate flags and UTF-8 encoding.
- Treat Name, Subject, and Message as plain text unless HTML is explicitly required. Where HTML is supported, apply a robust allowlist-based sanitizer.
- Avoid relying on blacklists of HTML tags or JavaScript function names, as these do not reliably prevent XSS.
- Implement a restrictive Content Security Policy and consider a WAF as additional protection, not as a replacement for secure output handling.
