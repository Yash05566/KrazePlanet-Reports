## Title
Open Redirect via URL Path Manipulation in Affirm

## Description
**Affected URL:** https://affirm.pwnedbox.site/

The application processes an alternative URL path format as an external redirect destination. Insufficient destination validation allows the browser to navigate away from the trusted domain through an HTTP 302 response.

## Steps to Reproduce

1. Open the following URL in the browser:
   ```text
   https://affirm.pwnedbox.site///bing.com?category=product&page=1
   ```
2. Inspect the HTTP response and confirm the 302 status code.
3. Verify that the `Location` header contains `///bing.com?category=product&page=1`.
4. Confirm that the browser navigates to Bing.

## POC (Proof of Concept)

**Payload Used:**

```text
https://affirm.pwnedbox.site///bing.com?category=product&page=1
```

**Reported Response:**

```http
HTTP/1.1 302 Found
Location: ///bing.com?category=product&page=1
```

**Screenshot 1:** Affirm application and the intercepted HTTP request in Burp Suite.



**Screenshot 2:** Burp Intruder response displaying the redirect status and external Location header.



**Screenshot 3:** Modified URL containing the external destination in the browser address bar.



**Screenshot 4:** Successful navigation to Bing following the redirect.



## Impact

- Trusted application links may be abused to direct visitors to phishing or malicious websites.
- This behavior may facilitate social engineering, credential theft, or disclosure of sensitive information.
- Misuse of the trusted domain in deceptive links may harm the application's reputation.

## Remediation

- Prefer predefined internal destinations and reject ambiguous or network-path references.
- Parse and normalize redirect targets before validation, permitting only approved schemes and destinations.
- Enforce a strict allowlist of trusted hosts and redirect to a safe default page when validation fails.
