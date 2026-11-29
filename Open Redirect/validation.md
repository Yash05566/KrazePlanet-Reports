## Title
Open Redirect in the Account Login Flow

## Description
**Affected URL:** https://validation.pwnedbox.site/

The login workflow accepts a user-controlled redirect destination through the `redir` parameter. Insufficient destination validation allows the browser to navigate outside the trusted application domain after the login process. The supplied test describes a redirect to Bing.

## Steps to Reproduce

1. Open the following URL in the browser:
   ```text
   https://validation.pwnedbox.site/?redir=/messages
   ```
2. Verify that the login page appears.
3. Continue the login process using an authorized lab account and inspect the request in Burp Suite.
4. Examine the redirect destination contained in the request.
5. Verify whether the browser navigates to `https://www.bing.com`.

**Payload Used:**

```text
https://validation.pwnedbox.site/?redir=llink?url=https://bing.com
```

## POC (Proof of Concept)

**Screenshot 1:** Login workflow with the modified redirect destination.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/602aea6a-c506-419f-81ee-9ca557ec8fb5" />

**Screenshot 2:** Browser navigation to the external Bing website.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/09996a25-3c67-4304-92da-818aafc4e5e2" />

## Impact

- Trusted application links could be abused to direct users to phishing or malicious websites.
- External redirects may facilitate social engineering and potential credential theft or sensitive information disclosure.
- Misuse of legitimate-looking links could undermine user trust and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations or validated relative paths over arbitrary redirect URLs.
- Parse and normalize destinations before validation, permit only approved schemes such as `https`, and use a safe fallback when validation fails.
- Enforce a strict allowlist of trusted destinations and reject unauthorized external hosts.
