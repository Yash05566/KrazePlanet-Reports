## Title
Open Redirect Through the URL Query Parameter

## Description
**Affected URL:** https://redirect.pwnedbox.site/

The application uses the `url` query parameter to determine the browser's redirect destination. Insufficient destination validation allows users to supply arbitrary external URLs. The reported behavior was demonstrated by modifying the redirect request in Burp Suite and navigating to an external domain.

## Steps to Reproduce

1. Open the following URL:
   ```text
   https://redirect.pwnedbox.site/?url=https%3A%2F%2Fwww.postgresql.org%2Fabout%2Fnews%2F
   ```
2. Observe the browser navigating to `https://www.postgresql.org/about/news/`.
3. Repeat the request with Burp Suite Proxy enabled.
4. Inspect the destination supplied through the `url` parameter.
5. Modify the destination using the following URL and forward the request:
   ```text
   https://redirect.pwnedbox.site/?url=https://bing.com
   ```
6. Verify that the browser navigates to Bing.

## POC (Proof of Concept)

**Affected Parameter:** `url`

**Payload Used:**

```text
https://redirect.pwnedbox.site/?url=https://bing.com
```

**Screenshot 1:** Original redirect request targeting the PostgreSQL News page.

<img width="959" height="503" alt="Screenshot 2026-11-29 154949" src="https://github.com/user-attachments/assets/b28d24bd-122a-4a26-890b-6151163cd5ac" />


**Screenshot 2:** External redirect destination modified through Burp Suite.

<img width="957" height="504" alt="Screenshot 2026-11-29 155042" src="https://github.com/user-attachments/assets/c03a393d-7cc1-4a4e-89f4-111253142198" />


**Screenshot 3:** Successful browser navigation to Bing.

<img width="959" height="506" alt="Screenshot 2026-11-29 155147" src="https://github.com/user-attachments/assets/5ed25152-155a-4b0c-94b6-229b96a54643" />
<img width="959" height="506" alt="Screenshot 2026-11-29 155147" src="https://github.com/user-attachments/assets/9c8f6cf6-9942-4f18-ac68-45b947217e14" />


## Impact

- Trusted application links may be abused to direct users to phishing or malicious websites.
- Deceptive redirects may facilitate credential theft, sensitive information disclosure, and social engineering.
- Misuse of the trusted domain may negatively affect the application's reputation.

## Remediation

- Prefer predefined internal destinations or validated relative paths over arbitrary redirect URLs.
- Parse and normalize destination URLs before checking their schemes and hosts against a strict allowlist.
- Reject unauthorized destinations and unsupported schemes, and redirect users to a safe default page when validation fails.
