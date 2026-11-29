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

**Payload Used:**

```html
'"><script src=https://xss.report/c/yash0801></script>
```

## POC (Proof of Concept)

### Screenshot 1: Test Input Entered in Support Ticket Fields

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/5c95ae39-2f79-46d5-930c-55199f3e062f" />

### Screenshot 2: Ticket Creation Confirmation and Reference ID

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/9ad0623d-01b7-4839-8af0-f71640f337c9" />

### Screenshot 3: Administrative Authentication Interface

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/75ad7eec-47af-46ac-9b43-eddcc77f86a2" />

### Screenshot 4: Stored Support Request in the Admin Dashboard

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/d5e6d6b9-efc2-4b35-9aae-43e4550351df" />
<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/123f2876-41d7-41d2-bc20-ea2dd8e8a7ae" />

### Screenshot 5: Callback Activity Associated with the Administrative Page

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/a1355503-1e32-4818-b3d9-7d72210c7a35" />

### Screenshot 6: Callback Evidence and Browser Context

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/5d3366d7-d295-44b8-bd46-98d72ff662bf" />

## Impact
- Unauthorized operations may be possible within an authenticated administrator's session, subject to application permissions and security controls.
- JavaScript may execute in the browser context of an administrator reviewing a stored ticket.
- Sensitive page content or script-accessible browser storage could potentially be exposed.

## Remediation
- Apply context-aware output encoding to all user-controlled ticket fields before rendering them. For PHP HTML text contexts, use `htmlspecialchars()` with appropriate encoding and flags.
- Treat ticket content as plain text unless HTML is explicitly required; otherwise use a maintained allowlist-based HTML sanitizer.
- Prevent executable markup and event handlers through safe rendering rather than relying on blacklists of JavaScript methods or HTML tags.
- Use a restrictive Content Security Policy and a properly configured WAF as additional protection, not as replacements for fixing insecure rendering.
