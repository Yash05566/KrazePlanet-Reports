## Title
Open Redirect Through the `next` Parameter in the Login Flow.

## Description
**Affected URL:** https://immediately.pwnedbox.site/

The application is vulnerable to an Open Redirect through the `next` parameter in its login functionality. Due to insufficient validation of user-supplied redirect destinations, an external URL can be provided to redirect users outside the trusted application after authentication.

The redirect mechanism fails to properly handle URL paths containing multiple forward slashes. A specially crafted value can therefore be interpreted by the browser as an external destination rather than a legitimate internal path. This behavior could allow attackers to abuse trusted application URLs for phishing and social engineering attacks.

## Steps to Reproduce

1. Access the crafted URL provided below.
2. Verify that the login page loads with the modified `next` parameter.
3. Complete the authentication process using an authorized test account.
4. Check whether the browser navigates to Bing instead of an internal application page.

## POC (Proof of Concept)

### Payload Used

```text
https://immediately.pwnedbox.site/accounts/login/?next=///bing.com
```

**Screenshot 2:** Browser address bar displaying the modified redirect URL.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/dc0b96a6-ae07-4d09-94df-59db9e5bd51f" />

**Screenshot 3:** External destination displayed following the login flow.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/b4712a7e-fa87-448b-844f-2615311d91ff" />


## Impact

- Trusted application links could be misused in social engineering campaigns.
- Users may be directed to fraudulent websites designed to collect credentials or sensitive information.
- Abuse of the redirect mechanism could undermine confidence in the application domain.
- Attackers could exploit the post-authentication redirect to lead users to fraudulent login pages, increasing the likelihood of credential theft by taking advantage of users' trust in the legitimate authentication process.

## Remediation

- Prefer predefined internal destinations rather than arbitrary user-supplied URLs.
- Normalize and parse redirect destinations before validation, rejecting ambiguous paths and unauthorized origins.
- Enforce a strict allowlist of approved destinations and fall back to a safe internal page when validation fails.
