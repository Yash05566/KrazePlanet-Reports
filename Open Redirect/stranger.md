## Title
Open Redirect through URL Path Manipulation in HackerOne

## Description
**Affected URL:** https://stranger.pwnedbox.site/

The application processes crafted URL paths containing backslashes as external redirect destinations. Insufficient destination validation allows the browser to navigate away from the trusted application domain.

## Steps to Reproduce

1. Visit https://stranger.pwnedbox.site/ and view the homepage.
2. Open the following URL or submit the request using Burp Suite Repeater:

   ```text
   https://stranger.pwnedbox.site/\\//bing.com/
   ```

3. Observe the reported HTTP 302 Found response.
4. Inspect the `Location` response header for the external destination.
5. Verify whether the browser navigates to Bing.

## POC (Proof of Concept)

**Affected Domain:** https://stranger.pwnedbox.site/

**Payload Used:**

```text
https://stranger.pwnedbox.site/\\//bing.com/
```

**Screenshot 1:** Target application homepage before redirect testing.



**Screenshot 2:** Burp Suite Intruder results displaying redirect responses.



**Screenshot 3:** Modified URL containing backslashes and an external hostname.



**Screenshot 4:** External Bing page confirming successful redirection.



## Impact

- Trusted application links may be abused to direct visitors to phishing or malicious websites.
- External redirection can facilitate social engineering and potential credential theft.
- Misuse of legitimate-looking links may undermine user trust and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations rather than arbitrary user-controlled URLs.
- Normalize and parse redirect destinations consistently, accounting for backslashes and protocol-relative URLs.
- Enforce a strict allowlist of approved hosts and schemes, such as HTTPS, and reject unauthorized destinations.
- Redirect users to a safe internal page whenever destination validation fails.
