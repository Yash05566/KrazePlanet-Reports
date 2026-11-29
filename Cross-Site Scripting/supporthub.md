## Title
Blind Stored XSS in SupportHub Customer Support Tickets

## Description
**Affected URL:** https://supporthub.pwnedbox.site/

SupportHub stores user-supplied content from the Name, Subject, and Message fields of its support ticket form. According to the reported test, this content is rendered insecurely in the administrative ticket interface, allowing stored JavaScript to execute when a ticket is viewed. An external callback was reported in the administrative context, indicating Blind Stored XSS.

## Steps to Reproduce
1. Navigate to `https://supporthub.pwnedbox.site/submit.php`.
2. Enter the authorized lab test payload in the Name, Subject, and Message fields.
3. Complete the Email field and submit the request.
4. Record the generated ticket ID after successful submission.
5. Sign in to the administrative interface using the authorized lab account.
6. Review the submitted ticket and verify the reported execution using your own lab evidence.

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert your authorized test payload here. -->

### Screenshot 1: Test Input Entered in Support Ticket Fields


### Screenshot 2: Ticket Creation Confirmation and Reference ID


### Screenshot 3: Administrative Authentication Interface


### Screenshot 4: Stored Support Request in the Admin Dashboard


### Screenshot 5: Callback Activity Associated with the Administrative Page


### Screenshot 6: Callback Evidence and Browser Context


## Impact
- Unauthorized operations may be possible within an authenticated administrator's session, subject to application permissions and security controls.
- JavaScript may execute in the browser context of an administrator reviewing a stored ticket.
- Sensitive page content or script-accessible browser storage could potentially be exposed.

## Remediation
- Apply context-aware output encoding to all user-controlled ticket fields before rendering them. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate encoding and flags.
- Treat ticket content as plain text unless HTML is explicitly required; otherwise use a maintained allowlist-based HTML sanitizer.
- Prevent executable markup and event handlers through safe rendering rather than relying on blacklists of JavaScript methods or HTML tags.
- Use a restrictive Content Security Policy and a properly configured WAF as additional protection, not as replacements for fixing insecure rendering.
