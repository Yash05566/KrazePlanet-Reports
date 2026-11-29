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

## POC (Proof of Concept)

### Payload Used

```text
https://vendhq.pwnedbox.site/\\\bing.com
```

**Screenshot 1:** Target homepage with the corresponding HTTP request captured in Burp Suite.



**Screenshot 2:** Intruder response results displaying HTTP 302 status codes for tested path variations.



**Screenshot 3:** Browser address bar containing the crafted backslash-based URL.



**Screenshot 4:** External Bing page displayed following the redirect.



## Impact

- The application's trusted domain could be abused to distribute deceptive links during social engineering campaigns.
- Users could be redirected to fraudulent pages intended to collect credentials or confidential information.
- Unexpected external navigation may undermine user confidence and damage the application's reputation.
- A misleading redirect could make suspicious links appear more credible to unsuspecting users.

## Remediation

- Prefer predefined internal destinations and avoid constructing redirects directly from untrusted path values.
- Normalize and parse URLs consistently before validation, rejecting ambiguous slash and backslash combinations.
- Restrict external redirects to explicitly approved HTTPS origins and use a safe internal fallback when validation fails.
