## Title
Reflected XSS with Potential Account Takeover - Pixeleet

## Description
**Affected URL:** https://pixeleet.pwnedbox.site/

**Affected Parameter:** `search`

The search feature reflects user-supplied content without adequate context-aware output encoding. The supplied test report describes JavaScript execution and an external interaction containing a session identifier. This indicates potential session exposure and account takeover if the exposed identifier remains valid. These findings require independent verification using authorized test accounts.

## Steps to Reproduce

1. Open https://pixeleet.pwnedbox.site/index.php.
2. Submit a harmless JavaScript execution marker through the `search` parameter in the authorized lab.
3. Verify whether the reflected input executes in the browser rather than appearing as plain text.
4. Document the execution evidence and assess session-cookie protections using your own test account.

## POC (Proof of Concept)

**Payload Used:**

[Insert independently verified, non-sensitive proof-of-execution payload]

**Screenshot 1: Search Interface and Affected Input Parameter**


**Screenshot 2: Prepared Reflected XSS Test Input**


**Screenshot 3: Recorded Burp Collaborator Interactions**


**Screenshot 4: Redacted HTTP Interaction Evidence**


**Screenshot 5: Authorized Test Account Verification**


## Impact

- Unauthorized actions may be possible within an affected user's authenticated session.
- Exposure of a valid session identifier may enable session hijacking.
- Account takeover is a potential consequence if session compromise is independently demonstrated.

## Remediation

- Apply context-aware output encoding to the reflected `search` parameter. In PHP HTML text contexts, use `htmlspecialchars()` with appropriate flags and encoding.
- Treat search input as plain text and use allowlist-based sanitization wherever HTML is intentionally supported.
- Protect session cookies with `HttpOnly`, `Secure`, and appropriate `SameSite` attributes.
- Deploy a restrictive Content Security Policy and consider a WAF as additional protection, not a substitute for fixing unsafe rendering.
