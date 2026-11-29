## Title
Open Redirect in Tumblr Logout Functionality

## Description
**Affected URL:** https://sso.pwnedbox.site/

The logout endpoint accepts a user-controlled destination through the `redirect_to` parameter. Insufficient URL validation allows the browser to navigate to an external domain after logout. This behavior may enable misleading links originating from a trusted application domain.

## Steps to Reproduce

1. Visit the following test URL in a browser:
   ```text
   https://sso.pwnedbox.site/
   ```
2. Inspect the HTTP response using Burp Suite and check for a 302 status code.
3. Verify the returned redirect header:
   ```text
   https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing%2ecom%5c@www.tumblr.com/dashboard
   ```
4. Observe whether the browser navigates to Bing instead of the intended Tumblr destination.

## POC (Proof of Concept)

**Affected Parameter:** `redirect_to`

**Payload Used:**
```text
https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing%2ecom%5c@www.tumblr.com/dashboard
```

**Screenshot 1:** Logout request captured from the Tumblr dashboard using Burp Suite.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/031c928f-7d52-4d2a-ac4f-91a0bdcd4eaf" />


**Screenshot 2:** Redirect response status code 302 displayed in Burp Intruder.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/f926adb1-d654-414e-bed4-f5ee74258be5" />

**Screenshot 3:** Modified logout URL containing the external destination.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/0f493d5d-f755-401e-906e-694014038707" />

**Screenshot 4:** External navigation to Bing demonstrating the redirect behavior.

<img width="958" height="506" alt="image" src="https://github.com/user-attachments/assets/69a145d3-3ac2-4e9e-93f0-f40b4e220dcc" />

## Impact
- Misleading links originating from the trusted domain may harm the application's reputation.
- Users could be redirected to malicious or phishing websites.
- The vulnerability may facilitate social engineering, credential theft, or sensitive information disclosure.

## Remediation
- Prefer predefined internal destinations or validated relative paths over arbitrary redirect URLs.
- Parse and normalize redirect destinations consistently, permit only approved schemes, and reject ambiguous URL formats.
- Enforce a strict allowlist of trusted hosts and return users to a safe default page when validation fails.
