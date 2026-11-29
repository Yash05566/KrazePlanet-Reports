## Title
Open Redirect in HackerOne Events Registration Flow

## Description
**Affected URL:** https://hackevents.pwnedbox.site/

The `/redirect` endpoint accepts a destination through the user-controlled `url` parameter without adequately restricting external destinations. The reported behavior allows a browser to navigate from the trusted event platform to Bing.

## Steps to Reproduce

1. Access the crafted URL provided below in a browser with Burp Suite configured.
2. Locate the corresponding request in Burp Suite.
3. Examine the response and verify the HTTP `302 Found` status.
4. Inspect the `Location` header for the external destination.
5. Confirm whether the browser navigates to `https://bing.com`.

### Payload Used

```text
https://hackevents.pwnedbox.site/redirect?url=/\\/bing.com/
```

## POC (Proof of Concept)

**Screenshot 1:** Event platform with the redirect request recorded in Burp Suite.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/6d0ff7b2-667d-4176-a1e9-5e3e9a2d428b" />

**Screenshot 2:** Intruder results displaying HTTP 302 redirect responses.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/5cc9d3e1-1f40-40ac-867b-d7939afb5bd3" />

**Screenshot 3:** Copy redirect URL.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/ce1b93ee-28c8-4905-a20d-714c610311d0" />

**Screenshot 4:** External Bing page displayed following the redirect.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/6193b0b4-d193-4cc6-8b01-071d26227726" />

## Impact

- Trusted application links could be misused to distribute deceptive URLs and undermine user confidence.
- Users may be directed to fraudulent websites designed to collect credentials or sensitive information.
- The vulnerability could support phishing and social engineering campaigns.

## Remediation

- Prefer predefined internal destinations rather than arbitrary user-supplied URLs.
- Normalize and parse redirect destinations before validating their scheme, hostname, and port against an explicit allowlist.
- Reject unauthorized external destinations and ambiguous URL formats, and use a safe internal fallback when validation fails.
