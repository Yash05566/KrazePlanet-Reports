## Title
Blind Stored XSS in DeskFlow Help Center

## Description
**Affected URL:** https://deskflow.pwnedbox.site/

The DeskFlow support ticket functionality fails to safely render stored user input from the **Your name**, **Subject**, and **Description** fields. According to the supplied test findings, submitted content executes JavaScript when a staff member opens the ticket in the administrative workspace. An external callback was reported as evidence of execution in the staff browser context.

## Steps to Reproduce
1. Navigate to https://deskflow.pwnedbox.site/request.php.
2. Complete the Email address field with valid test data.
3. Enter the authorized lab test payload into the Your name, Subject, and Description fields.
4. Submit the ticket using Send request.
5. Locate the request on the ticket tracking page.
6. Using an authorized staff account, open the submitted ticket in the staff workspace.
7. Verify the reported script execution using your own lab test evidence.

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert your verified lab test payload here. -->

### Screenshot 1: Test Input Submitted Through the Support Form



### Screenshot 2: Created Request on the Ticket Tracking Page



### Screenshot 3: Staff Workspace Authentication Screen



### Screenshot 4: Stored Ticket Content in the Staff Interface



### Screenshot 5: Callback Activity Associated With DeskFlow



### Screenshot 6: Detailed Callback Evidence From the Lab Test



## Impact
- Injected JavaScript may execute within an authenticated staff member's browser.
- Unauthorized operations may be possible within the permissions of the affected staff session.
- Sensitive page content and script-accessible browser storage may be exposed.

## Remediation
- Apply context-aware output encoding to all ticket fields before displaying them. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate flags and UTF-8 encoding.
- Treat submitted ticket content as plain text. If HTML is required, use a maintained allowlist-based HTML sanitizer.
- Prevent executable markup and unsafe event handlers through safe rendering practices rather than blacklisting individual JavaScript methods.
- Use a WAF and a restrictive Content Security Policy as additional defensive layers, not replacements for secure output handling.
