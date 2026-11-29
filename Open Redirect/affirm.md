## Title
Open Redirect via URL Path Manipulation in Affirm

## Description
**Affected URL:** https://affirm.pwnedbox.site/

The application processes an alternative URL path format as an external redirect destination. Insufficient destination validation allows the browser to navigate away from the trusted domain through an HTTP 302 response.

## Steps to Reproduce

1. Open the following URL in the browser:
   ```text
   https://affirm.pwnedbox.site/
   ```
2. Inspect the HTTP response and confirm the 302 status code.
3. Verify that the `Location` header contains `///bing.com?category=product&page=1`.
4. Confirm that the browser navigates to Bing.

**Payload Used:**

```text
https://affirm.pwnedbox.site///bing.com?category=product&page=1
```

## POC (Proof of Concept)

**Screenshot 1:** Affirm application and the intercepted HTTP request in Burp Suite.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/e97c32ba-b7dc-43e3-8827-b184dac55bf2" />

**Screenshot 2:** Burp Intruder response displaying the redirect status and external Location header.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/a8e0d8b1-1607-428b-a886-19294d4712f1" />

**Screenshot 3:** Modified URL containing the external destination in the browser address bar.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/5acc5b51-23ab-4a36-b229-926ceb9d5382" />

**Screenshot 4:** Successful navigation to Bing following the redirect.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/646f14c1-bd9e-49e7-881b-7d5ec82db1b5" />

## Impact

- Trusted application links may be abused to direct visitors to phishing or malicious websites.
- This behavior may facilitate social engineering, credential theft, or disclosure of sensitive information.
- Misuse of the trusted domain in deceptive links may harm the application's reputation.

## Remediation

- Prefer predefined internal destinations and reject ambiguous or network-path references.
- Parse and normalize redirect targets before validation, permitting only approved schemes and destinations.
- Enforce a strict allowlist of trusted hosts and redirect to a safe default page when validation fails.
