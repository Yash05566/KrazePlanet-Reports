## Title
Open Redirect through URL Path Manipulation in HackerOne

## Description
**Affected URL:** https://stranger.pwnedbox.site/

The application processes crafted URL paths containing backslashes as external redirect destinations. Insufficient destination validation allows the browser to navigate away from the trusted application domain.

## Steps to Reproduce

1. Visit https://stranger.pwnedbox.site/ and view the homepage.
2. Observe the reported HTTP 302 Found response.
3. Verify whether the browser navigates to Bing.

## POC (Proof of Concept)

**Affected Domain:** https://stranger.pwnedbox.site/

**Payload Used:**

```text
https://stranger.pwnedbox.site//\\/bing.com/
```

**Screenshot 1:** application homepage.

<img width="959" height="507" alt="image" src="https://github.com/user-attachments/assets/341cbf6a-87a0-4c13-a08c-0cf31a195d1a" />

**Screenshot 2:** Burp Suite Intruder results displaying redirect responses.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/f8edc53c-82dc-4296-b99b-8b0a6277ab6e" />
<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/23997297-fca4-41da-b707-d3dcee638669" />

**Screenshot 3:** Modified URL containing backslashes and an external hostname.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/006d570f-f324-45fe-b42c-ad05330f18b1" />

**Screenshot 4:** External Bing page confirming successful redirection.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/1e88687b-88d2-4830-ad89-77f65804e63b" />

## Impact

- Trusted application links may be abused to direct visitors to phishing or malicious websites.
- External redirection can facilitate social engineering and potential credential theft.
- Misuse of legitimate-looking links may undermine user trust and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations rather than arbitrary user-controlled URLs.
- Normalize and parse redirect destinations consistently, accounting for backslashes and protocol-relative URLs.
- Enforce a strict allowlist of approved hosts and schemes, such as HTTPS, and reject unauthorized destinations.
- Redirect users to a safe internal page whenever destination validation fails.
