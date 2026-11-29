## Title
Open Redirect in Tumblr Logout Functionality

## Description
**Affected URL:** https://sso.pwnedbox.site/

The logout endpoint accepts a user-controlled destination through the `redirect_to` parameter. Insufficient URL validation allows the browser to navigate to an external domain after logout. This behavior may enable misleading links originating from a trusted application domain.

## Steps to Reproduce

1. Visit the following test URL in a browser:
   ```text
   https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing.com%5C@www.tumblr.com/dashboard
   ```
2. Inspect the HTTP response using Burp Suite and check for a 302 status code.
3. Verify the returned redirect header:
   ```text
   Location: https://bing.com\@www.tumblr.com/dashboard
   ```
4. Observe whether the browser navigates to Bing instead of the intended Tumblr destination.

## POC (Proof of Concept)

**Affected Parameter:** `redirect_to`

**Payload Used:**
```text
https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing.com%5C@www.tumblr.com/dashboard
```

**Screenshot 1:** Logout request captured from the Tumblr dashboard using Burp Suite.



**Screenshot 2:** Redirect response status codes displayed in Burp Intruder.



**Screenshot 3:** Modified logout URL containing the external destination.



**Screenshot 4:** External navigation to Bing demonstrating the redirect behavior.



## Impact
- Misleading links originating from the trusted domain may harm the application's reputation.
- Users could be redirected to malicious or phishing websites.
- The vulnerability may facilitate social engineering, credential theft, or sensitive information disclosure.

## Remediation
- Prefer predefined internal destinations or validated relative paths over arbitrary redirect URLs.
- Parse and normalize redirect destinations consistently, permit only approved schemes, and reject ambiguous URL formats.
- Enforce a strict allowlist of trusted hosts and return users to a safe default page when validation fails.
