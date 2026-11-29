## Title
Path-Based Open Redirect in Vend VDP

## Description
**Affected URL:** https://vendhq.pwnedbox.site/

The Vend VDP application exhibits an Open Redirect vulnerability when processing specially formatted URL paths containing backslashes. Insufficient validation of these paths allows a redirect destination outside the application's trusted domain.

Differences in how URL paths are interpreted by the application and browser may cause an apparently internal path to resolve to an external website. The reported behavior involves an HTTP `302 Found` response and subsequent navigation to Bing.

## Steps to Reproduce

1. Visit the Vend VDP homepage and enable Burp Suite Proxy.
2. Enter the crafted URL provided in the Payload Used section.
3. Inspect the captured traffic and check for an HTTP `302 Found` response.
4. Examine the redirect destination and verify whether the browser navigates to Bing instead of remaining within the application.

### Payload Used

```text
https://vendhq.pwnedbox.site////bing.com
```

## POC (Proof of Concept)

**Screenshot 1:** Target homepage with the corresponding HTTP request captured in Burp Suite.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/67e7e97e-6f5f-478f-8bfd-3b92b70b63e1" />

**Screenshot 2:** Intruder response results displaying HTTP 302 status codes for tested path variations.

<img width="959" height="499" alt="image" src="https://github.com/user-attachments/assets/5a20b511-ea8c-4dfa-8ac0-3ae1ce1985d5" />

**Screenshot 3:** URL address bar containing the crafted backslash-based URL.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/61484e9f-a156-4911-bd27-82c2598e5903" />

**Screenshot 4:** External Bing page displayed following the redirect.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/2c8ce5b7-c4d4-490a-9d0d-6100b3dbdba6" />

## Impact

- The application's trusted domain could be abused to distribute deceptive links during social engineering campaigns.
- Users could be redirected to fraudulent pages intended to collect credentials or confidential information.
- Unexpected external navigation may undermine user confidence and damage the application's reputation.
- A misleading redirect could make suspicious links appear more credible to unsuspecting users.

## Remediation

- Prefer predefined internal destinations and avoid constructing redirects directly from untrusted path values.
- Normalize and parse URLs consistently before validation, rejecting ambiguous slash and backslash combinations.
- Restrict external redirects to explicitly approved HTTPS origins and use a safe internal fallback when validation fails.
