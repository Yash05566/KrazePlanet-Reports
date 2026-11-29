## Title
Open Redirect via Logout Destination Validation Bypass

## Description
**Affected URL:** https://zaption.pwnedbox.site/

The logout endpoint accepts a user-controlled destination through the `returnTo` parameter. The supplied test demonstrates that encoded characters and backslashes can bypass redirect validation, allowing navigation to an external domain.

## Steps to Reproduce

1. Open the following URL in a browser:
   ```text
   https://zaption.pwnedbox.site/logout?returnTo=/%2f%5c%5c%2fbing%2ecom%2f
   ```
2. Inspect the redirect response using Burp Suite.
3. Verify the HTTP `302 Found` status and the `Location: ///bing.com/` response header.
4. Confirm that the browser follows the redirect to Bing.

## POC (Proof of Concept)

**Affected Domain:** https://zaption.pwnedbox.site/

**Payload Used:**

```text
https://zaption.pwnedbox.site/logout?returnTo=/%2f%5c%5c%2fbing%2ecom%2f
```

**Reported Result:** HTTP `302 Found` with `Location: ///bing.com/`, followed by navigation to Bing.

**Screenshot 1:** Authenticated Zaption account displaying the logout option.



**Screenshot 2:** Burp Suite evidence of the redirect response and external Location header.



**Screenshot 3:** Encoded redirect destination supplied through the returnTo parameter.



**Screenshot 4:** Successful navigation to Bing following the logout redirect.



## Impact

- Trusted application links may be abused to direct users to phishing or malicious websites.
- Such redirects may facilitate social engineering and potential credential or sensitive information theft.
- Misuse of legitimate application URLs may undermine user trust and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations instead of arbitrary user-supplied URLs.
- Parse and normalize redirect targets before validation, rejecting ambiguous paths and unauthorized schemes or hosts.
- Enforce a strict allowlist of approved destinations and use a safe internal fallback when validation fails.
