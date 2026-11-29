## Title
Blind Stored XSS in TrustDesk Case Review

## Description
**Affected URL:** https://trustdesk.pwnedbox.site/

TrustDesk stores user-submitted report content and subsequently renders it within the staff case review interface. According to the supplied test findings, insufficient output encoding allows injected JavaScript to execute when a staff member opens the stored report. Execution in a separate administrative browser context makes this a Blind Stored XSS vulnerability.

## Steps to Reproduce

1. Navigate to https://trustdesk.pwnedbox.site/report.php.
2. Complete the required fields and enter a harmless XSS test marker in the **Report title** field.
3. Submit the report and record the generated case number.
4. Sign in to the staff workspace using an authorized lab account.
5. Open the submitted case and verify whether the test marker executes in the staff browser.
6. Record the execution evidence from your authorized test.

## POC (Proof of Concept)

**Payload Used:**

<!-- Insert your independently verified test payload here. -->

**Screenshot 1: Test Input Entered in the Report Submission Form**


**Screenshot 2: Successful Report Submission with Case Reference**


**Screenshot 3: TrustDesk Staff Authentication Screen**


**Screenshot 4: Stored Report Opened in the Administrative Case Viewer**


**Screenshot 5: Execution Evidence Associated with the Staff Review Page**


**Screenshot 6: Detailed Evidence of JavaScript Execution in the Review Context**


## Impact
- Injected JavaScript may execute within an authenticated staff member's browser.
- Unauthorized operations may be possible depending on staff permissions and existing security controls.
- Sensitive page content and script-accessible browser storage may be exposed.

## Remediation
- Apply context-aware output encoding to all report fields before rendering them in the staff interface. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate flags and UTF-8 encoding.
- Treat report content as plain text, or use an allowlist-based HTML sanitizer where rich text is required.
- Avoid relying on blocked JavaScript function names or individual HTML tags as the primary XSS defense.
- Deploy a restrictive Content Security Policy and consider WAF protection as additional safeguards, not replacements for secure rendering.
