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


**Payload Used:**

[Insert independently verified, non-sensitive proof-of-execution payload]

## POC (Proof of Concept)

**Screenshot 1: Crafting the Reflected XSS payload in the search parameter**

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/faf56115-c178-41ab-964f-2c70d17aa03b" />

**Screenshot 2: Successful JavaScript execution confirming Reflected XSS**

<img width="959" height="461" alt="image" src="https://github.com/user-attachments/assets/6eb87354-4c06-4c23-9e58-e9db52867781" />

**Screenshot 3: Preparing the payload to demonstrate session cookie exposure**

<img width="959" height="496" alt="image" src="https://github.com/user-attachments/assets/1e65c88d-0949-4293-8e0d-5b211fff7929" />

**Screenshot 4: Session cookie exposure evidence recorded on interacsh site.**

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/40e2d214-a68b-4b6a-a83b-594ffbe3b0b7" />

**Screenshot 5: Open new URL in the browser and Account access demonstrated using the exposed session **

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/f1c61d1c-4101-4b61-b833-81cfa8727ab0" />


## Impact

- Unauthorized actions may be possible within an affected user's authenticated session.
- Exposure of a valid session identifier may enable session hijacking.
- Account takeover is a potential consequence if session compromise is independently demonstrated.

## Remediation

- Apply context-aware output encoding to the reflected `search` parameter. In PHP HTML text contexts, use `htmlspecialchars()` with appropriate flags and encoding.
- Treat search input as plain text and use allowlist-based sanitization wherever HTML is intentionally supported.
- Protect session cookies with `HttpOnly`, `Secure`, and appropriate `SameSite` attributes.
- Deploy a restrictive Content Security Policy and consider a WAF as additional protection, not a substitute for fixing unsafe rendering.
