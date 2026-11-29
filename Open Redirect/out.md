## Title
Open Redirect in Semrush External Link Handler

## Description
**Affected URL:** https://out.pwnedbox.site/

The redirect endpoint accepts a user-supplied destination through the `url` parameter without adequate validation. Protocol-relative URLs can direct visitors from the trusted application to an external domain.

## Steps to Reproduce

1. Visit `https://out.pwnedbox.site/` in a browser.
2. Inspect the response and verify the HTTP 302 status code.
3. Confirm that the response includes the header `Location: //bing.com`.
4. Observe that the browser resolves the destination to `https://bing.com`.

## POC (Proof of Concept)

**Payload Used:**

```text
https://out.pwnedbox.site/?url=%2f%5c%5c%2fbing%2ecom%2f
```

**Screenshot 1:** External source link and corresponding HTTP request captured in Burp Suite.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/bcb7a02f-f5bc-4f92-9cc8-d66dfb946b42" />

**Screenshot 2:** HTTP 302 responses recorded during redirect testing in Burp Intruder.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/c44793a4-7b40-46be-9abd-de8189f3fd46" />

**Screenshot 3:** Copy URL containing the protocol-relative destination.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/d8db41a1-ece4-421e-ae63-64485aa6b97a" />

**Screenshot 4:** Successful browser navigation to the external Bing website.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/c73b817d-1fa4-48fe-adbc-a3eae78c0539" />

## Impact
- Trusted application links may be abused to disguise phishing destinations.
- Redirects to malicious websites may facilitate credential theft, information disclosure, or social engineering.
- Abuse of the redirect functionality may negatively affect the application's reputation.

## Remediation
- Prefer predefined internal routes instead of arbitrary user-supplied destinations.
- Parse and normalize redirect targets before validation, explicitly rejecting unauthorized protocol-relative URLs.
- Enforce a strict allowlist of approved external domains and schemes such as HTTPS. Redirect to a safe default page when validation fails.
