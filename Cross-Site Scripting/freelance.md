## Title
Blind Stored XSS in Freelance Project Inquiries

## Description
**Affected URL:** https://freelance.pwnedbox.site/

The project inquiry form stores user-supplied content from fields such as Full Name, Phone, and Message. Improper output encoding in the administrative inquiry panel allows stored HTML and JavaScript to execute when an administrator opens a submitted inquiry. Execution in a separate administrative browser is consistent with Blind XSS.

## Steps to Reproduce
1. Visit the affected website and open the Contact section.
2. Enter a test XSS payload into an affected inquiry field using your authorized lab callback endpoint.
3. Complete the remaining required fields and submit the inquiry.
4. Confirm that the application acknowledges the submission.
5. Sign in to the authorized lab admin interface at https://freelance.pwnedbox.site/admin/login.php.
6. Open the submitted inquiry and verify script execution using the test callback dashboard.

## POC (Proof of Concept)

**Screenshot 1 – XSS Test Input in the Project Inquiry Form**

<

**Screenshot 2 – Successful Inquiry Submission Confirmation**

<
**Screenshot 3 – Lab Administrative Authentication Page**

<

**Screenshot 4 – Submitted Inquiry Loaded in the Administrative Dashboard**

<

**Screenshot 5 – Callback Evidence from the Administrative Inquiry Page**

<

**Screenshot 6 – Injected Markup and Script Execution Evidence in the DOM**

<

## Impact
- Injected JavaScript may execute within an authenticated administrator's browser.
- Information available to scripts on the affected page, including accessible browser storage, could be exposed.
- Unauthorized administrative actions may be possible depending on application permissions and security controls.

## Remediation
- Apply context-aware output encoding to all user-controlled inquiry fields. In PHP HTML contexts, use `htmlspecialchars()` with appropriate flags and encoding.
- Treat inquiry fields as plain text and use allowlist-based HTML sanitization wherever rich HTML is explicitly required.
- Avoid relying on blacklists of HTML tags or JavaScript functions, as these do not reliably prevent XSS.
- Use a restrictive Content Security Policy and a WAF such as Cloudflare as additional defense-in-depth measures, not substitutes for secure rendering.
