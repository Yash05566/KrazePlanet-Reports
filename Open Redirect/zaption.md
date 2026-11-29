## Title
Open Redirect via Logout Destination Validation Bypass

## Description
**Affected URL:** https://zaption.pwnedbox.site/

The logout endpoint accepts a user-controlled destination through the `returnTo` parameter. The supplied test demonstrates that encoded characters and backslashes can bypass redirect validation, allowing navigation to an external domain.

## Steps to Reproduce

1. Open the following URL in a browser:
   ```text
   https://zaption.pwnedbox.site/
   ```
2. Inspect the redirect response using Burp Suite.
3. Verify the HTTP `302 Found` status and the redirected response header.
4. Confirm that the browser follows the redirect to Bing.

**Payload Used:**

```text
https://zaption.pwnedbox.site/logout?returnTo=//\\/bing.com/
```

## POC (Proof of Concept)

**Reported Result:** HTTP `302 Found` with `Location: ///bing.com/`, followed by navigation to Bing.

**Screenshot 1:** Authenticated Zaption account displaying the logout option.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/9988bdf1-6877-43d0-a4fa-4c50c3433ee4" />

**Screenshot 2:** Burp Suite evidence of the redirect response and external Location header.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/465af993-952a-4e44-b145-c1c5b1bdd1b7" />

**Screenshot 3:** Encoded redirect destination supplied through the returnTo parameter.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/26d68d7a-8d10-4859-aa79-0ad11888921e" />

**Screenshot 4:** Successful navigation to Bing following redirect.

<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/0f19e843-a804-4066-80d6-f106026e99b9" />

## Impact

- Trusted application links may be abused to direct users to phishing or malicious websites.
- Such redirects may facilitate social engineering and potential credential or sensitive information theft.
- Misuse of legitimate application URLs may undermine user trust and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations instead of arbitrary user-supplied URLs.
- Parse and normalize redirect targets before validation, rejecting ambiguous paths and unauthorized schemes or hosts.
- Enforce a strict allowlist of approved destinations and use a safe internal fallback when validation fails.
