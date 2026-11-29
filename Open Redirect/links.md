## Title
Open Redirect Through URL Path Manipulation in Omise

## Description

**Affected URL:** https://links.pwnedbox.site/

The Omise application permits external redirection through a manipulated URL path. Supplying multiple forward slashes followed by an external hostname causes the application to return an HTTP 302 redirect without adequately validating the destination.

## Steps to Reproduce

1. Visit the following URL in a browser:
   ```text
   https://links.pwnedbox.site////bing.com/index.php?category=developers&page=1
   ```
2. Inspect the HTTP response and observe the 302 redirect status.
3. Confirm that the browser navigates to `https://www.bing.com/index.php?category=developers&page=1`.

## POC (Proof of Concept)

**Affected Domain:** https://links.pwnedbox.site/

**Payload Used:**

```text
https://links.pwnedbox.site////bing.com/index.php?category=developers&page=1
```

**Screenshot 1:** Original Omise Developer Blog and its intercepted HTTP request.



**Screenshot 2:** Burp Intruder results displaying 302 responses for redirect test cases.



**Screenshot 3:** Browser navigation using the manipulated URL path.



**Screenshot 4:** External Bing destination reached after redirection.



## Impact

- Malicious links may appear to originate from a legitimate application domain, potentially damaging its reputation.
- Users can be redirected to attacker-controlled or phishing websites.
- This behavior may facilitate social engineering and potential credential or sensitive information theft.

## Remediation

- Prefer predefined internal destinations and reject ambiguous paths, including those beginning with multiple forward slashes.
- Parse and normalize redirect destinations before validation, restrict permitted schemes, and use a safe fallback when validation fails.
- Enforce a strict allowlist of trusted destinations and reject unauthorized external hosts.
